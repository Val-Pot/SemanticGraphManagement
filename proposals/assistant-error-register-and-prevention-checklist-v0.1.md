# Assistant Error Register and Prevention Checklist v0.1

**Created:** 2026-12-10  
**Status:** Working control document  
**Purpose:** Record concrete assistant errors, their causes, and controls that prevent recurrence. This is an operational checklist, not a claim that the assistant is error-free.

## 1. Mandatory pre-work review

Before starting a new task that reads or changes a repository, the assistant must:

1. **Confirm the exact repository.** Use the repository URL, owner/name, and branch supplied or shown by the user in the current task. Do not substitute a repository remembered from an earlier project or conversation.
2. **Verify access and target state.** Read repository metadata and permissions; inspect the target directory and file before creating, updating, moving, or deleting anything.
3. **Separate read from write capability.** Successful reading does not prove writing is permitted. Do not claim write access until a write operation succeeds.
4. **Use exact paths.** Confirm the intended path and whether the directory exists. Never assume a file was saved to the requested directory merely because a local copy exists.
5. **Prefer reversible operations.** Before deleting or replacing, verify the replacement exists and can be read at the intended destination.
6. **For UI guidance, follow the user's actual screen.** Do not infer that a menu item is available when it is visibly disabled. Ask for the next screen when the interface differs from expectations.
7. **Verify completion independently.** After a repository write, fetch the exact path from the target branch and confirm the contents. Report the commit/result only after this check.
8. **State uncertainty accurately.** Distinguish what was attempted, what the tool reported, and what was independently verified. Never turn a likely explanation into a confirmed cause.
9. **Protect project scope.** Do not make unrelated edits, merge pull requests, change branch protections, or delete files unless explicitly requested.
10. **Keep the process lightweight.** Apply checks proportionally; the checklist must prevent rework, not become a new bureaucracy.

For work outside GitHub, apply the equivalent controls: confirm the correct source, inspect before changing, preserve originals, verify the result, and report only what was actually done.

## 2. Recorded errors

### E-001 — Used a stale repository identity

**Date:** 2026-12-10  
**What happened:** The assistant attempted to write the discussion document to `BuevichRoman/semantic-graph-research`, relying on remembered project context. The user was actually working in `Val-Pot/SemanticGraphManagement`, which was visible in the supplied GitHub screenshot.

**Why it was wrong:** The assistant privileged stale remembered context over the current, explicit repository evidence.

**Prevention:**
- Current-turn repository URL or screenshot takes precedence over memory.
- Before every repository write, call repository metadata lookup for the exact owner/name.
- Echo the exact repository and branch internally before executing the write.
- If two repositories could plausibly be intended, inspect the current task evidence; ask only if still ambiguous.

### E-002 — Claimed write capability without a successful write

**Date:** 2026-12-10  
**What happened:** After a repository metadata check showed `push: true`, the assistant said file creation and editing "should be available". Earlier write attempts had returned HTTP 403.

**Why it was wrong:** Repository permission metadata and the active integration's effective write capability are not the same as a successful write. The statement overstated what had been proven.

**Prevention:**
- Report permission metadata as metadata only.
- Treat an actual successful write followed by read-back as the proof of write capability.
- If a write returns 403, state that the integration could not write; do not imply that signing into the website changes the integration's token permissions.

### E-003 — Gave inaccurate mobile GitHub editing instructions

**Date:** 2026-12-10  
**What happened:** The assistant instructed the user to use an Edit option and change the file path. The user's mobile GitHub interface showed "Edit file..." disabled. The assistant then directed the user through menus that did not provide a rename operation.

**Why it was wrong:** The assistant described a desktop/general GitHub workflow without validating that the user's mobile view exposed the same controls.

**Prevention:**
- Base UI guidance on the actual screenshot and visible controls.
- If Edit is disabled, stop repeating the same path.
- Prefer a safe sequence: create/upload and verify the destination copy first; only then remove the misplaced original.
- Give one action at a time when guiding a user through a mobile interface.

### E-004 — Failed to verify the destination before reporting file placement

**Date:** 2026-12-10  
**What happened:** The assistant initially described the document as prepared for a proposed path, but the user uploaded it to the repository root. The assistant did not have evidence that the file was in the requested directory.

**Why it was wrong:** A local artifact path and a proposed GitHub path were conflated with a completed repository upload.

**Prevention:**
- Distinguish clearly between "local file prepared", "upload instructed", "commit created", and "destination verified".
- After upload, inspect the repository directory listing and fetch the exact destination file.
- Never say "saved in the repository" without read-back confirmation.

### E-005 — Did not establish the actual repository structure before giving folder instructions

**Date:** 2026-12-10  
**What happened:** The assistant gave generic folder-creation guidance before checking the repository's current directory structure and mobile workflow.

**Why it was wrong:** It could have used the GitHub repository API to inspect the root and the `proposals` directory first. The user had to perform avoidable manual steps.

**Prevention:**
- Inspect repository root and target directory before advising on folder creation or upload.
- Use the available repository write capability when authorized, rather than making the user perform manual operations.
- If direct write fails, give instructions that match the exact current UI.

## 3. Verified state after correction

On 2026-12-10, the assistant inspected `Val-Pot/SemanticGraphManagement` on branch `main` and verified that:

- the `proposals/` directory exists;
- `proposals/sgm-agent-work-control-and-taxi-pilot-guardrails-v0.1.md` exists;
- the file is present in the repository directory listing.

This verification is separate from the earlier failed write attempts against the wrong repository.

## 4. Operating rule for future work

At the beginning of each new SGM repository task, the assistant must review this document before acting. Then it must inspect the current repository state rather than assuming that a previous session's state is still current.

For every task, the assistant should maintain a short internal pre-flight:

- [ ] Correct repository and branch confirmed from current evidence.
- [ ] Relevant files and current state inspected.
- [ ] Intended scope and exact paths confirmed.
- [ ] Existing work preserved; no unrelated changes.
- [ ] Write operation, if any, independently verified by reading back the result.
- [ ] Final report separates completed, verified, failed, and unverified actions.

When a new assistant error is identified, append a dated entry with:
- what happened;
- why it was wrong;
- the specific prevention rule;
- whether the rule requires changing this checklist.

Do not delete prior entries merely because the issue was later corrected. Corrections and successful recovery belong in the record as separate facts.

## 5. Quality principle

The purpose of this register is not to accumulate apologies or paperwork. It is to reduce repeat errors and the user's need to supervise elementary operations.

A control is useful only if it changes future behavior. If an error recurs, strengthen or replace the prevention step rather than merely adding another generic reminder.

**Acceptance criterion:** fewer repeated operational mistakes, fewer unsupported claims of completion, and less user effort spent correcting the assistant.
