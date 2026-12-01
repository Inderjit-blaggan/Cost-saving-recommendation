# Plan: Best-practices README on manual changes in production

Status: PLANNED, awaiting approval. No project files edited in this phase.

## 1. Objective / Ask

* **Core Problem Statement:** Create a second README, separate from the cost-saving one, that gives best practices for handling manual (console or CLI) changes made to production infrastructure that is managed with Terraform. Topic comes from the pasted r/devops discussion: a capacity fix made in the console was never put back into code, later caused a surprising `terraform plan` diff, and one reviewer nearly scaled prod down by applying it. The README covers emergency change handling, drift detection, reconciliation, and prevention. Out of scope: the Reddit thread itself (it is cited, not reproduced), tooling purchase decisions, and changes to the cost-saving `Readme.md`.
* **Proposed file:** `Best-Practices-Manual-Prod-Changes.md` in the project folder. Chosen so it sits next to `Readme.md` and the name says what it covers. Tell me if you want a different name.
* **Target Environment:** AWS with Terraform (matches the earlier cost work: ECS, RDS, OpenSearch, EC2). Output is Markdown only.
* **Prerequisites & Access:** Write access to the project folder. No AWS, Terraform, or Git access is needed to write the README.

**Assumptions (change if wrong):**
1. Same style as `Readme.md`: short intro, numbered sections, each with a `<details>`/`<summary>` drop-down of specific actions.
2. Points are written as practices, not as one team's incident. No team names or account IDs.
3. The Reddit thread is cited by link only. Any phrase from it is paraphrased, with no quote over 15 words.
4. Terraform specifics (such as `lifecycle { ignore_changes }` for autoscaled desired counts) are included only where they are standard Terraform behavior. Exact tool names (for example driftctl, Terraform Cloud drift detection, AWS Config) are stated as options, not requirements.

## 2. Execution Plan (Sequential)

1. **Discovery & Validation (read-only, done):**
   - Project folder contains `Readme.md` (14,008 bytes, nine cost points) and `plans/` with two plan files. No existing best-practices file, so no naming conflict.
   - No Terraform files exist in this repo. The README describes practice and does not need them.
   - Re-check in Work phase: `Best-Practices-Manual-Prod-Changes.md` does not exist before writing.

2. **Implementation / Staging (after approval, via /work):**
   1. Write the new file with this outline:
      - `# Best Practices: Manual Changes in Production`
      - Intro (2–3 lines): why manual changes happen, and that the goal is to keep code and reality matched.
      - Numbered sections, each with a summary and a `<details>` drop-down:
        1. **Make an emergency path explicit.** A documented break-glass route for prod changes, with who may use it and when. Capacity fixes must not depend on a slow pipeline with no alternative.
        2. **Record every manual change at the time it is made.** Open a ticket or change record with the resource ID, the change, the reason, and the owner, and tag the resource with a change reference.
        3. **Set a reconcile deadline.** The change must be either added to code or reverted within a fixed window (for example, the next business day). Name an owner for that deadline.
        4. **Detect drift on a schedule.** Run `terraform plan` in a read-only job on a timer, alert on any diff, and store the output. Options include drift detection in Terraform Cloud or a scheduled pipeline.
        5. **Audit who changed what.** Use CloudTrail and AWS Config to link each diff to a user, time, and reason, so an unexplained diff can be traced quickly.
        6. **Plan before you apply, every time.** Never apply a plan that contains changes you cannot explain. Stop, find the source, and reconcile first. Make the plan output a required review step in pipelines.
        7. **Let autoscaling own its numbers, safely.** Where autoscaling changes ECS desired counts or ASG sizes, use `lifecycle { ignore_changes }` (or equivalent) so routine scaling does not show as drift. Keep the scaling limits in code.
        8. **Make the code path fast enough to use.** If the pipeline is too slow for capacity fixes, shorten it (targeted applies, cached plans, a scaling variable change) so people are not tempted to use the console.
        9. **Limit who can change prod by hand.** Use IAM and organization policies so console or CLI writes to production resources need a break-glass role, with session logging.
        10. **Hold a short review after each manual change.** Check whether it was reverted, codified, or accepted, and record the decision.
      - `## Sources`: link to the Reddit discussion, and links to Terraform and AWS documentation only if checked in the Work phase.
3. **Rollback / Contingency:**
   - The file is new and untracked. If the content is wrong, delete and rewrite it. Nothing else is touched.
   - If a claim about a Terraform or AWS feature cannot be checked, leave it out or mark it "verify", and report it rather than guessing.

## 3. Tool & MCP Matrix

| Stage | Tool / MCP Server | Scope (Read / Write / Admin) | Justification |
| :--- | :--- | :--- | :--- |
| Discovery (done) | Bash (`ls`, `git log`) | Read-only | Confirm project state and no naming conflict |
| Discovery (Work) | Bash (`ls`) | Read-only | Confirm target file does not exist |
| Execution | Write (filesystem) | Write | Create the new README |
| Optional | WebSearch (standard) | Read-only | Only to confirm a Terraform or AWS feature name. Not required. |
| Verification | Bash (`grep`, `wc`) | Read-only | Check headings, tag balance, no personal identifiers, no long quotes |

No AWS, Terraform, Jira, Confluence, or Slack calls. No git commits unless asked.

## 4. Verification & Exit Criteria

* **Validation Commands:**
  - `grep -c "<details>" Best-Practices-Manual-Prod-Changes.md` and `grep -c "</details>"` → both equal 10.
  - `grep -n "^## " Best-Practices-Manual-Prod-Changes.md | head -20` → headings in order, then Sources.
  - `grep -nEi "@|frontlineed|singh|account" Best-Practices-Manual-Prod-Changes.md | head` → no personal identifiers or account IDs.
  - `grep -c "reddit.com" Best-Practices-Manual-Prod-Changes.md` → at least 1.
  - Quote check: no passage copied from the Reddit text longer than 15 words (manual review of the Sources and intro).
* **Definition of Done (DoD):**
  1. `Best-Practices-Manual-Prod-Changes.md` exists in the project folder with 10 numbered sections, each with a `<details>` drop-down of at least 5 specific actions.
  2. The intro and sections cover all four themes: emergency path, recording and reconciling changes, drift detection, and prevention.
  3. The Terraform `ignore_changes` point is included with a caveat about scope.
  4. Tag counts match, and the Reddit thread is cited by link only.
  5. `Readme.md` is unchanged (hash check before and after).
  6. `/verify` reports DONE.

## 5. Estimated Token Budget & Footprint

* **Estimated Planning Input / Output:**
  - Input: ~10,000 tokens (planner protocol, CLAUDE.md, pasted discussion, repo listing)
  - Output: ~2,800 tokens (this plan)
* **Estimated Execution Footprint:**
  - Single-shot execution: one Write of ~4–5 KB, plus 3–4 verification commands.
  - Expected tool output volume: Low (<1k tokens).
  - Total Estimated Task Overhead: ~8,000 tokens (Work + Verify).
* **Token Optimization Advice:**
  - Check the file with `grep -n` and `wc`, not by printing it back.
  - Write the file in one Write call.
  - Skip WebSearch unless a feature name is unclear.

---

**Approve to proceed with /work, or tell me what to change.**
