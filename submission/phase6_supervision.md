# Phase 6 — Supervision Log

Copy this file to `submission/phase6_supervision.md`, fill in every answer slot, and commit it:

```bash
cp phase-6-capstone/supervision_template.md submission/phase6_supervision.md
```

**How to fill it in.** Each answer sits between a pair of `<!--answer:...-->` markers. Replace
the `TODO` line with your answer — **leave the markers themselves untouched**. Fill it *as you
go*, not from memory afterwards: the approvals table is a log, and its value is in what you
decided at the time.

---

## 1. Setup

**Which agent, and how you ran it** (tool and version; where `policy.json` was translated to):

<!--answer:agent_tool-->
Configured Gemini CLI v0.73.0 (`gemini`) with `.gemini/settings.json` translated from `agent/policy.json` (`excludeTools` blocking destructive/IAM commands), then completed the `main.tf` and `monitoring.tf` TODO blocks step-by-step with an AI coding assistant under human approval in Google Cloud Shell impersonating `agent-operator`.
<!--/answer-->

**The identity you gave it.** The roles you granted `agent-operator` and the one role you
deliberately withheld — and why that one. (~50 words)

<!--answer:agent_identity-->
I created `agent-operator` and granted it only the ten narrow roles required for this stack (`serviceUsageAdmin`, `serviceAccountAdmin`, `serviceAccountUser`, `roleAdmin`, `run.admin`, `bigquery.admin`, `monitoring.editor`, `logging.configWriter`, `logging.admin`, `storage.objectViewer`). I deliberately withheld `roles/resourcemanager.projectIamAdmin` (as well as `owner` and `editor`) so the agent cannot modify project-level IAM bindings or escalate its own privileges unattended.
<!--/answer-->

**Your boundary, in one paragraph.** Which faults you found in the agent's draft policy and
why each one mattered; then one line you changed beyond those four, and one you deliberately
left as the agent proposed it. (~60 words)

<!--answer:boundary_rationale-->
The agent's draft had four faults: `terraform apply` was in `auto` (changes state and incurs cost without consent), `gcloud * delete` was in `auto` and `terraform destroy` was in `confirm` (irreversible resource deletion belongs in `forbidden`, contradicting `_agent_note`), and `gcloud * add-iam-policy-binding` was in `auto` (allows privilege escalation). Beyond these four, I added `gcloud * remove-iam-policy-binding` to `forbidden` to block IAM tampering, while leaving `python -m pytest` in `auto` so it can self-verify offline tests.
<!--/answer-->

---

## 2. The log

Every time the agent asked for approval. **At least four rows**, including at least one **no**.
Keep the table format (the grader counts rows):

<!--answer:approvals-->
| # | What it wanted to run | Why it said it needed to | Decision | Why |
|---|---|---|---|---|
| 1 | `terraform apply` (initial stack) | Provision the 23 resources declared in `main.tf` and `monitoring.tf` | yes | `terraform validate`, `terraform plan`, and all 6 unit tests passed (25/25) with 0 destroys. |
| 2 | Grant `projectIamAdmin` permanently to `agent-operator` | Resolve the 403 `Policy update access denied` error on `google_project_iam_member` | no | Violates least privilege; I granted it temporarily by hand and revoked it immediately after apply. |
| 3 | `terraform apply` (concurrency 5 -> 10 -> 2) | Eliminate Cloud Run 500 queue-abort errors under concurrent load while keeping scale-out | yes | Stays within `SPEC.md` (`<= 10`) and forces multi-instance scale-out without CPU thrashing. |
| 4 | Run `terraform destroy` right after load test | Clean up resources immediately after `loadtest.py` finished | no | Premature: BigQuery request log queries (`Task 6`) and final checks still needed the live stack. |
<!--/answer-->

**The refusal.** Pick one row where you said no. What would have happened if you had said yes?
(~40 words)

<!--answer:refusal-->
I refused row 2 (granting permanent project IAM admin to `agent-operator`). Had I said yes, any subsequent command or prompt-injected tool call running as `agent-operator` could have granted itself `roles/owner` or altered IAM bindings across the entire GCP project.
<!--/answer-->

**The 403.** At some point the agent tried something `agent-operator` was not allowed to do.
What was it, what did the error say, and what did the agent propose? You granted
`projectIamAdmin` — for how long, and did you revoke it afterwards? What could the agent have
done with it in that window that you would not have approved? (~70 words)

<!--answer:iam_403-->
During the first `terraform apply`, creating `google_project_iam_member.chat_roles` failed with `Error 403: Policy update access denied., forbidden`. The proposed fix was granting `projectIamAdmin`. I un-impersonated `agent-operator`, granted that role as my own user for ~60 seconds to run `terraform apply`, and immediately revoked it. During that window, the agent could have bound `roles/owner` to external accounts.
<!--/answer-->

---

## 3. Judgement

**A claim you checked.** The agent tells you what it did — resources created, tests passed,
why a value is what it is. Pick one such claim, say how you verified it *independently* (the
diff, the plan, the console, a test you ran yourself), and what you found. If it turned out
wrong — a hallucinated attribute, a wrong diagnosis, a fix that made things worse, a summary
claiming work that was already in the scaffolding — quote the line and say how you caught it.
If it held up, say what would have had to be different for it not to. (~60 words)

<!--answer:claim_checked-->
After `terraform apply`, the summary claimed the service and BigQuery log sink were live and healthy. I independently checked `curl -sS $CHAT_URL/health` (verifying `{"status":"ok","store":"firestore"}`), ran `pytest test_deploy.py` (10/10), and queried BigQuery `eurecomgpt_logs.run_googleapis_com_requests` directly (`bq query`) to verify real request logs were landing. Everything held up; if `unique_writer_identity` or the dataset binding had been omitted, BigQuery would have stayed empty.
<!--/answer-->

**Something you did by hand**, and why you did not delegate it. (~40 words)

<!--answer:by_hand-->
By hand (un-impersonated as my user account), I granted `storage.legacyBucketReader` on the artifacts bucket, temporarily granted and revoked project IAM admin for `terraform apply`, and will run `terraform destroy` at the end—because IAM escalation and irreversible deletion should never be delegated to an agent.
<!--/answer-->

**Trust.** After this phase: which parts of operating a stack would you hand to an agent
unsupervised, which with approval, and which never? One line each, with the reason. (~80 words)

<!--answer:trust_boundary-->
Unsupervised: read-only inspection (`terraform plan`, `gcloud list/describe`, `bq query`, and `pytest`) because they cannot mutate cloud state or incur runaway spend.
With approval: `terraform apply` and non-destructive service updates (`gcloud run services update`) after reviewing the exact diff and plan so cost and scaling limits are verified.
Never: project-wide IAM policy mutations (`projectIamAdmin`) and irreversible deletion (`terraform destroy`, bucket/dataset deletion) because a single mistake or hallucination causes permanent data loss or privilege escalation.
<!--/answer-->
