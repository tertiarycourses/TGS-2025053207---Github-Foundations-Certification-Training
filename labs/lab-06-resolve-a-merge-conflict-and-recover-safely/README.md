# Lab 06 — Resolve a Merge Conflict and Recover Safely

**Exam domain:** Work with GitHub Repositories (10–15%)

**Objective:** Diagnose conflict markers, complete a merge and choose a safe recovery command for common mistakes.

## Scenario

Two contributors changed the same README sentence and Git cannot decide which version to keep.

## Deliverable

A resolved merge conflict plus a tested restore, unstage and revert decision record

**Tools:** Git Bash or terminal, GitHub.com, GitHub Desktop conflict helper, text editor, Excel workbook

## Detailed procedure

1. Change one selected README sentence locally but do not push it yet.
2. Change the same sentence differently on GitHub and commit the remote edit.
3. Commit the local version, then run git pull and observe the conflict message without using a destructive reset.
4. Run git status and identify the unmerged path and the merge currently in progress.
5. Open README.md, locate the conflict markers and explain the current, separator and incoming sections.
6. Resolve the sentence deliberately, remove all markers, stage README.md and complete the merge commit.
7. Push the resolved history and verify both original commits plus the resolution in the graph.
8. Create a harmless unstaged edit and practise git restore; stage another harmless edit and practise git restore --staged.
9. Create and push a harmless commit, then reverse it safely with git revert <commit> and push the revert.
10. Record the conflict cause, resolution decision and why restore, restore --staged and revert affect different states.

## Evidence workbook

Open `Lab-06-Evidence-Starter.xlsx` before you begin. Record every action, result, URL or screenshot reference, status, and reviewer note. The completed workbook is a worked example only; replace sample URLs with your own evidence.

## Acceptance criteria

- [ ] Conflict markers are removed
- [ ] Merge completes without lost history
- [ ] Recovery commands are distinguished
- [ ] Resolution and revert are evidenced

## Completion evidence

Submit the completed Excel workbook together with any screenshots requested by the trainer. Never paste passwords, personal access tokens, private keys, recovery codes, or real secrets into the workbook.
