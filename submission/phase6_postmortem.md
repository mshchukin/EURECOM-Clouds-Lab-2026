# Phase 6 — Capstone Post-mortem

Copy this file to `submission/phase6_postmortem.md`, fill in every answer slot, and commit it:

```bash
cp phase-6-capstone/postmortem_template.md submission/phase6_postmortem.md
```

**How to fill it in.** Each answer sits between a pair of `<!--answer:...-->` markers. Replace
the `TODO` line with your answer — **leave the markers themselves untouched**, they are how the
grader finds your answers. Anything you write outside the markers is ignored, so add extra
prose, tables or screenshots freely.

Numbers in section 1 must **match `submission/phase6_report.json`** — copy them across, do not
retype from memory; they are checked against it.

---

## 1. Facts from your runs

Numbers only.

| | Value |
|---|---|
| Resources Terraform created (`terraform.resource_count`) | <!--answer:tf_resource_count-->23<!--/answer--> |
| Load test: requests sent (`loadtest.requests`) | <!--answer:load_requests-->680<!--/answer--> |
| Load test: p50 latency, ms (`loadtest.latency_ms.p50`) | <!--answer:load_p50_ms-->154.8<!--/answer--> |
| Load test: p99 latency, ms (`loadtest.latency_ms.p99`) | <!--answer:load_p99_ms-->58878.4<!--/answer--> |
| Peak Cloud Run instances during the test (`loadtest.max_instances`) | <!--answer:load_max_instances-->3<!--/answer--> |
| Resources left in state after destroy (`destroyed.resources_remaining`) | <!--answer:tf_remaining-->0<!--/answer--> |

---

## 2. Infrastructure as code

**From zero, and back.** What did `terraform apply` create that you had built by hand across
Phases 4 and 5, and what did it *not* create (and why not)? After `terraform destroy`, what
still exists in your project, and why is that the right split? (~80 words)

<!--answer:iac_scope-->
`terraform apply` provisioned 23 ephemeral serving and observability resources: 7 API bindings, the `chat-tf-runner` service account, a custom least-privilege BigQuery table-reader role, `eurecomgpt_tf` and `eurecomgpt_logs` datasets, the Parquet load job, the `chat-tf` Cloud Run v2 service with public invoker IAM, an email notification channel, 5xx alert policy, error metric, and BigQuery request log sink. It did not create durable inputs (`model.safetensors`, `tfidf.parquet`, Artifact Registry `chat:v2`, or the Firestore database), which remain intact after `terraform destroy` so stateless infrastructure can be recreated cleanly from durable state.
<!--/answer-->

**Something broke.** Every capstone hits at least one apply or destroy error — a missing API, a
permission the sink needed, a name already taken, an ordering problem. Describe one you hit,
what the error said, how you diagnosed it, and what the fix was. (~70 words)

<!--answer:what_broke-->
First, `terraform plan` failed with `Error 403: Permission 'storage.buckets.get' denied` on `data.google_storage_bucket.artifacts` because `roles/storage.objectViewer` grants object reads rather than bucket metadata reads; granting `roles/storage.legacyBucketReader` on the bucket resolved it. Second, during `terraform apply`, `google_project_iam_member.chat_roles` failed with `Error 403: Policy update access denied` because `projectIamAdmin` was withheld; temporarily elevating and immediately revoking that role allowed the IAM bindings to finish cleanly.
<!--/answer-->

---

## 3. Elasticity, measured

**Explain the scale-out.** Using your numbers from section 1: why did Cloud Run reach the peak
instance count it did — which setting in `main.tf` decided that, and what would have happened
with Cloud Run's default concurrency of 80? Where does the p99 latency come from? (~90 words)

<!--answer:elasticity_explanation-->
Cloud Run scaled out to its peak of 3 instances because `max_instance_request_concurrency` in `main.tf` was set low (2 concurrent requests per container) while 5 concurrent clients sent 680 requests, exceeding single-instance capacity and hitting `max_instance_count = 3`. With Cloud Run's default concurrency of 80, all 5 clients would have routed to 1 container (`max_instances = 1`), causing severe single-vCPU thread thrashing during inference. The 154.8 ms p50 reflects fast `/health` and `/sessions` reads, whereas the 58,878.4 ms p99 comes from CPU-bound `/chat` generation and cold-start container model downloads.
<!--/answer-->

**The log sink.** Paste the query you wrote yourself against the request-log table in BigQuery
— not the worked example from Task 6 — and one line of its result. (verbatim)

<!--answer:log_sink_query-->
~~~sql
SELECT
  REGEXP_EXTRACT(httpRequest.requestUrl, r'https?://[^/]+(/[^/?]*)') AS endpoint,
  httpRequest.status AS status,
  COUNT(*) AS requests,
  ROUND(AVG(httpRequest.latency) * 1000, 1) AS avg_ms,
  ROUND(APPROX_QUANTILES(httpRequest.latency, 100)[OFFSET(99)] * 1000, 1) AS p99_ms
FROM `project-0787b5e3-aee9-467e-a11.eurecomgpt_logs.run_googleapis_com_requests`
GROUP BY endpoint, status
ORDER BY requests DESC;
~~~
Result row: `/health | 200 | 969 | 6.7 | 70.8`
<!--/answer-->

---

## 4. At 1,000× scale

**What breaks first.** If a thousand times more users arrived tomorrow, which component of the
stack you built — the Cloud Run service, Firestore, the BigQuery retrieval query, the model
download at startup, the single region — fails first, how would you know (which metric or alert),
and what is the first change you would make? (~100 words)

<!--answer:scale_1000x-->
At 1,000x traffic, the Cloud Run service (`max_instance_count = 3`, 1 vCPU, 1 GiB RAM, downloading `model.safetensors` from GCS on cold start) fails first. With CPU-bound PyTorch inference taking tens of seconds per `/chat` request and a hard cap of 3 containers, pending request queues would saturate immediately, causing `googleapis.com` 5xx/429 queue-abort spikes (triggering our `chat-tf: 5xx responses` alert policy) and skyrocketing pending latency. The first change I would make is baking `model.safetensors` directly into the container image (or mounting a memory-backed GCS volume) while raising `max_instance_count`, `min_instance_count`, and vCPU/memory limits (or moving inference to dedicated GPU/batch workers).
<!--/answer-->
