# Plan: Add cost-saving points 2–9 to Readme.md

Status: PLANNED, awaiting approval. No project files edited in this phase.

## 1. Objective / Ask

* **Core Problem Statement:** Extend `Readme.md` with eight more numbered cost-saving points (2–9), each as a `<details>`/`<summary>` drop-down with specific actions inside, in the same style as point 1. Leave the point 1 (ARM64) section unchanged.
* **Chosen points and why:**
  2. **Savings Plans and Reserved Instances**: largest committed-use lever for steady ECS/EC2/RDS/OpenSearch baseline; low engineering effort.
  3. **Spot capacity for interruptible work**: ECS/EC2 batch, workers, CI runners; high savings but needs interruption handling.
  4. **Rightsizing (EC2, RDS, OpenSearch, EBS)**: Compute Optimizer recommendations; covers the "right-size instance and storage" idea, so separate points for RDS/OpenSearch are folded in here.
  5. **Non-production scheduling**: stop/start dev and test RDS, EC2, and ECS services outside working hours.
  6. **S3 storage lifecycle and Intelligent-Tiering**: lifecycle rules for old, infrequently accessed data.
  7. **NAT Gateway data-processing cost**: VPC endpoints for S3/DynamoDB and AWS services; reduce cross-AZ and NAT traffic.
  8. **CloudWatch Logs retention and volume**: set retention, reduce verbose logs, export cold logs.
  9. **Unused EBS volumes and old snapshots**: find unattached volumes and snapshots past their retention need; review, then snapshot-tag and delete with approval. Added per your request.
* **Dropped from candidate list (and why):**
  - Separate RDS and OpenSearch right-sizing points: merged into point 4 to avoid repetition.
* **Target Environment:** AWS (ECS, RDS, OpenSearch, EC2, Db2 on EC2 if applicable). Output is Markdown only.
* **Prerequisites & Access:** Write access to the project folder. No AWS access needed for the README itself.

**Assumptions (change if wrong):**
1. Each drop-down has 6–10 specific actions, named AWS tools (Cost Explorer, Compute Optimizer, Savings Plans recommendations, S3 Storage Lens, VPC flow logs, etc.), and a short "verify before acting" note where facts change over time.
2. No specific discount percentages are stated. The README points readers to Cost Explorer or AWS pricing pages instead, since these figures change.
3. Db2 is mentioned only where relevant (for example, non-production scheduling), and vendor licensing is flagged for confirmation.
4. Point 9 is written as a review-first process. Nothing is deleted by the README itself; deletions require explicit approval and a documented snapshot-retention check.
5. Sources section stays at the bottom; new sources are AWS documentation URLs only if verified in the Work phase. Otherwise, no new links.

## 2. Execution Plan (Sequential)

1. **Discovery & Validation (read-only, done):**
   - `grep` on `Readme.md`: headings found are `## 1. Use ARM64...`, one `<summary>`, and `## Sources`. Matches the plan assumptions.
   - `plans/` contains only `arm64-cost-saving-readme.md`. No naming conflict.
   - Re-check in Work phase: `grep -c "<details>" Readme.md` returns 1 before the edit.

2. **Implementation / Staging (after approval, via /work):**
   1. Insert sections 2–9 between point 1's `</details>` and `## Sources`, using `Edit` (not a full rewrite).
   2. Each section: `## N. <Title>`, a one-paragraph summary, then `<details><summary>Recommendations for <topic></summary>` with a numbered list, then `</details>`.
   3. Keep point 1 byte-for-byte identical. Confirm with `grep -n "^## 1\." Readme.md` before and after.
   4. Append an entry for each step to `## Execution Log` in this plan file.

3. **Rollback / Contingency:**
   - Before editing, copy the current README to the Scratchpad or note its line count (27 lines). If the edit breaks point 1 or the Sources section, restore from the copy.
   - If a section cannot be written with confidence from known AWS practice, leave it out and report it, rather than inventing specifics.

## 3. Tool & MCP Matrix

| Stage | Tool / MCP Server | Scope (Read / Write / Admin) | Justification |
| :--- | :--- | :--- | :--- |
| Discovery (done) | Bash (`grep`, `ls`) | Read-only | Confirm current structure and no naming conflict |
| Discovery (Work) | Bash (`grep -c`, `wc -l`) | Read-only | Confirm point 1 is unchanged before edit |
| Execution | Edit (filesystem) | Write | Insert sections 2–9 into Readme.md |
| Optional | WebSearch (standard mode) | Read-only | Only if a specific AWS feature name needs checking. Not required. |
| Verification | Read / Bash (`grep`, `head`) | Read-only | Check structure, tag balance, point 1 unchanged |

No AWS API calls, no Jira/Confluence/Slack, no git commits unless asked.

## 4. Verification & Exit Criteria

* **Validation Commands:**
  - `grep -c "<details>" Readme.md` and `grep -c "</details>" Readme.md` → both equal 9.
  - `grep -n "^## " Readme.md | head -20` → headings 1–9 in order, then Sources.
  - `grep -n "reddit.com" Readme.md | head -3` → Sources link still present.
  - Diff check: `sed -n '5,23p' Readme.md | md5sum` before and after → same hash (point 1 unchanged).
  - `grep -nEi "@|frontlineed|singh" Readme.md | head` → no personal identifiers.
* **Definition of Done (DoD):**
  1. Readme.md has points 1–9, each with a `<details>` drop-down.
  2. Points 2–9 each have at least 6 specific, actionable items naming real AWS features or practices.
  3. Point 1 is unchanged (hash match).
  4. Tag counts match (9 details, 9 summaries, 9 closing tags).
  5. No specific discount percentages are stated without a source.
  6. `/verify` reports DONE.

## 5. Estimated Token Budget & Footprint

* **Estimated Planning Input / Output:**
  - Input: ~14,000 tokens (planner protocol, CLAUDE.md, prior plan context, README grep)
  - Output: ~3,200 tokens (this plan)
* **Estimated Execution Footprint:**
  - Single-shot execution: one Edit inserting ~4–5 KB of Markdown, plus 3–4 verification commands.
  - Expected tool output volume: Low (<1k tokens).
  - Total Estimated Task Overhead: ~9,000 tokens (Work + Verify).
* **Token Optimization Advice:**
  - Use `grep -n` and `sed -n` ranges to check the README; do not print the whole file.
  - Use one Edit call for the insertion instead of several.
  - Skip WebSearch unless a feature name is unclear.

---

**Approve to proceed with /work, or tell me what to change.**

## Execution Log

- Step 1 (Discovery): details/summary counts 1/1 before edit; 27 lines; point 1 hash `c653a886…` (lines 5–23). Pass.
- Step 2.1 (Insert points 2–9 before Sources via Edit): added sections 2–9, each with a summary and a `<details>` drop-down of 6–8 items. Pass.
- Step 3 (Verify): details 9/9, summary 9, headings 1–9 then Sources, point 1 hash unchanged (`c653a886…`), no personal identifiers, 164 lines. Pass.
- Deviations: none. Skipped: none.

Next: run `/verify`.
