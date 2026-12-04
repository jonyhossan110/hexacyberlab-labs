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

