# Plan: Cost-saving README, point 1 (ARM64 compute)

Status: PLANNED, awaiting approval. No project files edited yet.

## 1. Objective / Ask

* **Core Problem Statement:** Create `Readme.md` (currently empty, untracked, no commits in repo) with a numbered list of cost-saving recommendations. This plan covers **point 1 only: moving CPU compute from x86-64 to ARM64**. Each point is a collapsible drop-down (`<details>`/`<summary>`) whose body holds recommendations specific to that point. Out of scope: other cost points, editing the Reddit source, benchmarking real workloads (no access given).
* **Source material:** r/devops thread on ARM64 vs x86-64 pricing (flair "Vendor / market research"). Key claims to represent accurately, paraphrased, not quoted at length:
  - Price-per-compute comparison across major providers; claimed savings roughly 20–25%, and about 30% in the normalized (Geekbench) example.
  - Caveats raised in the thread: binaries/images must be built for arm64, compatibility bugs that cannot be reproduced on ARM, legacy apps without ARM builds, the claim is not validated on real workloads, and provider capacity can be short.
* **Target Environment:** AWS (per user's stated environment: ECS, RDS, OpenSearch, EC2). Assumed ARM64 offering = AWS Graviton. Output is a Markdown file only.
* **Prerequisites & Access:** Write access to `/Users/macbook/Documents/GitHub/Cost-saving-recommendation/`. No AWS access needed. No credentials.

**Assumptions (change if wrong):**
1. Audience is the platform team, so the README is written for engineers, not executives.
2. Point 1 is the only section now; the README is structured so more numbered points can be added later.
3. Specific AWS instance family names are given as examples and marked "verify current availability", since they change.
4. Links: only the Reddit thread URL from the request. No other external sources are cited unless verified in the Work phase.

## 2. Execution Plan (Sequential)

1. **Discovery & Validation (read-only, done in planning):**
   - `git status` shows only `Readme.md` untracked; no commits on `main`; no `plans/` existed (created now, empty apart from this file).
   - No other project files exist to check for x86-specific build config. Nothing else to inventory.
   - Re-check in Work phase: `Readme.md` still empty before overwrite (`wc -c Readme.md`).

2. **Implementation / Staging (after approval, via /work):**
   1. Write `Readme.md` with this structure:
      - `# Cost-Saving Recommendations`
      - Short intro (2–3 lines): purpose, and that each point has a drop-down with specific actions.
      - `## 1. Use ARM64 (Graviton) for CPU compute` followed by a one-paragraph summary: the claimed 20–25% price saving, note that the figure comes from a single price/Geekbench comparison and needs validation on own workloads.
      - Inside the point: a `<details><summary>Recommendations for ARM64</summary>` block containing:
        - Inventory: list x86-only components (AMIs, container images, Lambda/ECS task definitions set to `X86_64`, third-party binaries, native dependencies).
        - Build: publish multi-arch container images (`docker buildx` for `linux/amd64,linux/arm64`); build arm64 in CI (native ARM runners or QEMU, with the speed caveat).
        - Compute: pilot on Graviton instance families for stateless ECS services first; verify current instance families and region availability before sizing.
        - Managed services: check ARM support per service before switching (RDS, OpenSearch, Db2 is a vendor-software question: confirm the vendor support matrix before any change).
        - Benchmark: test real workloads (latency, throughput, cost per unit of work), not only synthetic scores.
        - Capacity: keep an x86 fallback or mixed capacity provider/Auto Scaling group so one ARM shortage does not stop scaling; note that the thread reports a provider running out of ARM capacity.
        - Compatibility: watch for native extensions, prebuilt wheels/npm native modules, and floating-point/SIMD-dependent code; reproduce any ARM-only bug on x86 as the thread suggests.
        - Dev parity: developers on ARM laptops should run the same arm64 images locally.
        - Rollback: switch traffic back to the x86 target group or capacity provider; keep x86 images published until the ARM path is proven.
      - `## Sources` with the Reddit thread URL: https://www.reddit.com/r/devops/comments/1y9rzgk/ (the thread ID from the pasted link).
   2. Keep the Markdown plain (GitHub-flavored), no personal info, no external images.

3. **Rollback / Contingency:**
   - The file is untracked and was empty before: restore by overwriting with an empty file (`: > Readme.md`) or deleting it, after confirming with the user.
   - If the `<details>` block renders badly on the target viewer, fall back to a `### Recommendations` heading (drop-down lost, content kept).
   - If the content is wrong after review, edit in place; no repo history to protect yet.

## 3. Tool & MCP Matrix

| Stage | Tool / MCP Server | Scope (Read / Write / Admin) | Justification |
| :--- | :--- | :--- | :--- |
| Discovery (done) | Bash (`git status`, `ls`) | Read-only | Confirm repo state, untracked file, no existing plans |
| Discovery (Work) | Bash (`wc -c`, `head`) | Read-only | Confirm Readme.md still empty before write |
| Execution | Write / Edit (filesystem) | Write | Create `Readme.md` in the project |
| Verification | Read (filesystem), Bash (`grep`, `head`) | Read-only | Check structure, `<details>` tags, link, no personal info |
| Optional | WebFetch / web-fetch agent | Read-only | Only if a claim must be checked against AWS docs (instance families, service ARM support). Not required for the draft. |

No AWS, Slack, Jira or Confluence calls. No git commits unless the user asks.

## 4. Verification & Exit Criteria

* **Validation Commands:**
  - `wc -c /Users/macbook/Documents/GitHub/Cost-saving-recommendation/Readme.md` → non-zero.
  - `grep -c "<details>" Readme.md` and `grep -c "</details>" Readme.md` → equal and ≥ 1.
  - `grep -n "^## " Readme.md | head -20` → shows point 1 heading and Sources.
  - `grep -n "reddit.com" Readme.md | head -5` → thread link present.
  - `grep -nEi "@|frontlineed|singh" Readme.md | head` → no personal identifiers (expect no output).
  - Visual check: open file in a Markdown preview; the drop-down toggles and lists render.
* **Definition of Done (DoD):**
  1. `Readme.md` exists in the project folder, non-empty, valid Markdown.
  2. Contains a numbered point 1 about ARM64 cost saving.
  3. Point 1 has a `<details>`/`<summary>` drop-down whose contents are recommendations specific to ARM64 (at least 6 distinct actions from section 2).
  4. The 20–25% claim is attributed to the thread and marked as unvalidated.
  5. Caveats from the thread (binary compatibility, legacy apps, capacity) are all present.
  6. Reddit link present; no quoted passage longer than 15 words; no personal details.
  7. `/verify` reports DONE against this section.

## 5. Estimated Token Budget & Footprint

* **Estimated Planning Input / Output:**
  - Input: ~9,000 tokens (planner protocol, global CLAUDE.md, pasted Reddit thread, repo discovery)
  - Output: ~2,500 tokens (this plan)
* **Estimated Execution Footprint:**
  - Single-shot execution: one Write of a ~1 KB–2 KB Markdown file, plus 2–3 verification commands.
  - Expected tool output volume: Low (<1k tokens).
  - Total Estimated Task Overhead: ~6,000 tokens (Work + Verify).
* **Token Optimization Advice:**
  - Use `grep`/`head` on the README during verify rather than printing the whole file back.
  - Do not paste the Reddit thread into the README or into work logs; cite the link only.
  - If web checks are needed for AWS instance names, limit to one targeted search.

---

**Approve to proceed with /work, or tell me what to change.**

## Execution Log

- Step 1 (Discovery re-check): `wc -c Readme.md` → 0 bytes before write; matches plan assumption. Pass.
- Step 2.1 (Write Readme.md): created `Readme.md` with title, intro, point 1 summary (20–25% claim marked as unvalidated), `<details>` drop-down with 10 ARM64 recommendations, and Sources section with the Reddit link. Pass.
- Deviations: none.
- Skipped: none. Plan steps 2.2 onward (none defined beyond writing the file) and rollback not needed.

Next: run `/verify`.
