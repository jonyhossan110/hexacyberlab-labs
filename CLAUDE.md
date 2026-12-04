# HexaCyberLab Labs — project context (owner-written, keep short)

Owner: Md. Jony Hassain, founder of HexaCyberLab. He designed and built this
project himself. It is a LOCAL-ONLY, deliberately vulnerable practice-lab
platform for learning ethical hacking safely on his own machine (like OWASP
Juice Shop / DVWA, but his): 110 labs, 11 categories, Node gateway on
localhost:4000, 4 tiers (Beginner/Intermediate/Advanced/Elite), real-stack
sample apps. All data is seed/demo data. Nothing is production or client data.

RULES:
- The vulnerabilities in the labs are INTENTIONAL teaching features. Never
  report an intended vuln as a bug. DO check whether it actually triggers as
  designed — a designed vuln that does not trigger is a real defect.
- Audit = read + test only. Do NOT modify lab code unless the owner asks in
  this session.
- Work ONE category at a time. Write each category report to
  D:\HexaLabs\audit\reports\<category-folder-name>.md with per-lab sections:
  RUN TEST result + exact errors (file:line) / ERRORS / REMOVE-AND-SET /
  IMPROVE-OR-REMAKE verdict (KEEP / IMPROVE / REMAKE + one-line reason) /
  intended vulns that do not trigger.
- Token discipline: use local tools first (search, test runs) and read only
  the files you need; keep reports structured and skip pleasantries.
- Full brief: D:\HexaLabs\audit\AUDIT-BRIEF.md — read it before auditing.

---
## PUSH PROTOCOL (Jony's order, 2026-12-04)

When a category's rebuild is COMPLETE (all labs verified, pass counts matching the audit, and the rebuild report written), push it to GitHub in the same session:
1. Create or switch to the branch for the category: `git checkout -B rebuild/category-<NN>` (e.g. rebuild/category-01). NEVER commit or push rebuild work directly to main â€” main stays at the live v3.2 until Jony merges.
2. Stage ONLY that category's folder plus CLAUDE.md: `git add 0X-<category-folder> CLAUDE.md`.
3. Commit with the message: `Rebuild v4: Category <NN> <category name> â€” audit fixes applied, all labs verified on clean runs` (add the real pass counts from the rebuild report).
4. Push: `git push -u origin rebuild/category-<NN>`.
5. If the push fails with an authentication error, STOP and tell Jony in the terminal â€” do not retry with any other credential method, do not ask for a password or token in chat. Jony signs in once himself via the Git Credential Manager browser prompt; after that pushes work silently.
6. Report the branch name and the push result in the final summary.


---
## AUTO-PUSH STANDING ORDER (Jony, 2026-12-04 18:06)

Jony's standing instruction: EVERY category, when its rebuild is complete, is pushed AUTOMATICALLY â€” Claude must NOT stop to ask for confirmation before pushing. The full cycle for each category is one flow: audit -> rebuild -> verify -> write the rebuild report -> commit -> push to rebuild/category-<NN> -> report the push result. The GitHub credential is already saved on this PC, so pushes run silently. Only stop before pushing if verification FAILED (a pass count below the audit count that could not be resolved) â€” then report the failure instead of pushing. This order stays in force for all 11 categories until Jony changes it.


---
## PUSH RULE CHANGE â€” CLAUDE NEVER PUSHES (Jony, 2026-12-04 18:33)

The PUSH PROTOCOL and AUTO-PUSH STANDING ORDER above are CANCELLED as of now. Category 01's push was the LAST push Claude will ever make in this repo. New flow for every category: when the rebuild is complete and verified, Claude COMMITS locally on the branch rebuild/category-<NN> (same staging and commit-message rules), then STOPS and tells Jony in the terminal: the branch name, the commit hash, and the exact command `git push -u origin rebuild/category-<NN>`. Jony runs the push himself from the Antigravity terminal. Claude must never run git push, git push --force, or any other command that writes to the remote, in any session, until Jony personally reverses this order in chat.


---
## CONTINUATION DISCIPLINE (Jony's standing order, reinforced 2026-12-04 19:40)

During audit and rebuild cycles, do NOT stop at checkpoints to ask permission â€” the standing order is to keep going lab by lab until the cycle is complete. When you hit uncertainty (a hook you cannot yet trigger, a check that came out unclear, a payload you have not read yet), do this instead of stopping: (1) write the uncertainty into the report as an OPEN item with what you tried and what remains unknown, (2) move on to the next lab or step, (3) return to open items at the end. Stop and report ONLY when truly blocked: a tool or environment failure you cannot work around, a missing file, or a verification failure that cannot be resolved. End-of-turn summaries are fine, but they must never be framed as a request for permission to continue work that is already ordered.

