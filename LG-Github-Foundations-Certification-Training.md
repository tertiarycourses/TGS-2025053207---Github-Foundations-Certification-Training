# GitHub Foundations Certification Training — Learner Guide

**Course Code:** TGS-2025053207  |  **Version:** v2.1  |  **Release date:** 15 August 2026

## Course learning outcomes

- LO1: Analyze GitHub components and coordinate release scheduling with collaborators to align processes.
- LO2: Select appropriate Git scripts for integrating and deploying software products.
- LO3: Configure software products and deploy releases using Git configuration tests.
- LO4: Diagnose issues identified during GitHub configuration testing by interpreting configuration test results.
- LO5: Identify potential improvements to software configuration, deployment processes, and code elements.
- LO6: Implement modifications to software products and processes for improved functionality.

## GH-900 exam blueprint

Exam blueprint current as of January 2026; Microsoft Learn page updated 19 February 2026.

- **Domain 01 — Understand Git and GitHub Basics (25–30%)**: Version control · Git areas and states · commands · accounts · GitHub Flow · Markdown
- **Domain 02 — Work with GitHub Repositories (10–15%)**: Repository structure · templates · files · branches · insights
- **Domain 03 — Collaborate Using GitHub (10–15%)**: Issues · pull requests · discussions · notifications · Pages
- **Domain 04 — Apply Modern Development Practices (10–15%)**: Actions · Copilot · Codespaces · dev containers · github.dev
- **Domain 05 — Manage Projects with GitHub (5–10%)**: Projects · views · fields · workflows · milestones · insights
- **Domain 06 — Understand Privacy, Security and Administration (10–15%)**: 2FA · passkeys · roles · visibility · rulesets · EMU · policy
- **Domain 07 — Explore the GitHub Community (5–10%)**: Open source · Sponsors · Marketplace · InnerSource · discovery

## Source and safety notes

This guide uses the current Microsoft Learn GH-900 study guide, official Git and GitHub documentation, the supplied tertiarycourses/githubtutorial repository, W3Schools Git tutorial, GitHub Learn, GitHub Education resources, the approved course page, and useful coverage retained from the previous 458-slide deck. GitHub interfaces change; use feature names and purpose as the stable reference.

Never place passwords, personal access tokens, SSH private keys, recovery codes, API keys, or real secrets in a repository, screenshot, assessment, or Excel workbook.

## Git command reference

Use this cycle: inspect first, change deliberately, verify the next snapshot, then publish. Angle-bracket values are placeholders; replace them without typing the brackets.

| Command | Purpose |
|---|---|
| `git --version` | Verify that Git is installed and available. |
| `git config --global user.name "Your Name"` | Set the author name used in new commits. |
| `git config --global user.email "you@example.com"` | Set the author email used in new commits. |
| `git init` | Create a new local Git repository in the current folder. |
| `git clone <url>` | Copy a remote repository and configure origin. |
| `git status -sb` | Show the branch plus concise working-tree and staging state. |
| `git diff` | Inspect unstaged changes before selecting them. |
| `git add <file>` | Stage a named file for the next commit. |
| `git add -p` | Select individual change hunks to stage. |
| `git diff --staged` | Review exactly what the next commit will contain. |
| `git commit -m "Message"` | Create a local snapshot with an outcome-based message. |
| `git log --oneline --graph --all --decorate` | Read compact history, branches and pointers. |
| `git show HEAD` | Inspect the latest commit and its patch. |
| `git branch` | List local branches and identify the current branch. |
| `git switch -c <branch>` | Create and switch to a focused branch. |
| `git switch main` | Return to the main branch. |
| `git merge <branch>` | Integrate a completed branch into the current branch. |
| `git branch -d <branch>` | Delete a branch only after Git confirms it is merged. |
| `git remote -v` | Inspect remote fetch and push endpoints. |
| `git fetch origin` | Update remote-tracking references without changing working files. |
| `git branch -vv` | Inspect upstream tracking plus ahead/behind information. |
| `git pull --ff-only origin main` | Fetch and fast-forward without creating an unexpected merge commit. |
| `git push -u origin <branch>` | Publish a branch and establish its upstream. |
| `git restore <file>` | Discard an unstaged local change to a file. |
| `git restore --staged <file>` | Unstage a file while keeping its working-tree edits. |
| `git revert <commit>` | Create a new commit that safely reverses shared history. |

## Domain 01 — Understand Git and GitHub Basics (25–30%)

Version control · Git areas and states · commands · accounts · GitHub Flow · Markdown

### Core concepts

- **Version control:** History, traceability, rollback and safe parallel work.
- **Git vs GitHub:** Distributed version control locally; collaboration platform in the cloud.
- **Core objects:** Repository, working tree, staging area, commit, branch, HEAD, remote and tag.
- **GitHub Flow:** Branch → commit → pull request → review → merge → deploy.
- **Account choices:** Personal accounts, organisations and enterprises solve different governance needs.
- **Command literacy:** status, diff, add, commit and log turn file changes into deliberate snapshots.

### Lab 01 — Install Git, Git Bash and GitHub Desktop

**Objective:** Prepare and verify a safe local Git toolchain before working with repositories.

**Scenario:** Northstar Learning is onboarding a new contributor on Windows or macOS and needs a repeatable setup record.

**Deliverable:** A verified Git/Git Bash and GitHub Desktop installation with identity and default-branch configuration

**Tools:** https://git-scm.com/install/, https://desktop.github.com/download/, Git Bash or terminal, Excel evidence workbook

#### Detailed procedure

1. **Action:** Open https://git-scm.com/install/, select the operating system and download the current installer or follow the platform installation method.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 5 of the Excel Evidence Log.
2. **Action:** On Windows, complete the Git for Windows installation and confirm that Git Bash is available from the Start menu; on macOS or Linux, open the installed terminal environment.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 6 of the Excel Evidence Log.
3. **Action:** Open Git Bash or a terminal and run git --version; record the exact version and terminal name in Excel.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 7 of the Excel Evidence Log.
4. **Action:** Open https://desktop.github.com/download/, choose the correct Windows or macOS installer and install GitHub Desktop.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 8 of the Excel Evidence Log.
5. **Action:** Launch GitHub Desktop, sign in to the training GitHub account and confirm the configured Git executable and preferred editor.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 9 of the Excel Evidence Log.
6. **Action:** Configure user.name, a verified or GitHub no-reply user.email, and init.defaultBranch main from Git Bash or the terminal.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 10 of the Excel Evidence Log.
7. **Action:** Run git config --list --show-origin and confirm which file supplies the identity and default-branch values.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 11 of the Excel Evidence Log.
8. **Action:** Create or sign in to a personal GitHub account and enable 2FA, or record the trainer demonstration where policy prevents account changes.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 12 of the Excel Evidence Log.
9. **Action:** Capture the Git version, Git Bash/terminal verification, GitHub Desktop sign-in and configuration evidence in Excel without recording credentials.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 13 of the Excel Evidence Log.

#### Acceptance criteria

- [ ] Git version is recorded
- [ ] Git Bash or terminal works
- [ ] GitHub Desktop is signed in
- [ ] Identity and default branch are verified

#### Reflection questions

1. Which GitHub object or control was the best fit, and why?
2. What evidence proves the final state rather than only the attempted action?
3. What would you change for an organisation or enterprise environment?

### Lab 02 — Create and Clone a Training Repository

**Objective:** Create a remote repository and understand how clone establishes a local copy and origin remote.

**Scenario:** The onboarding team needs a safe repository that every later lab can reuse.

**Deliverable:** A public northstar-git-lab repository cloned locally with a verified origin remote

**Tools:** GitHub.com, Git Bash or terminal, GitHub Desktop, Markdown, Excel evidence workbook

#### Detailed procedure

1. **Action:** Create a public repository named northstar-git-lab with README.md and an appropriate .gitignore template.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 5 of the Excel Evidence Log.
2. **Action:** Copy the HTTPS clone URL and identify the owner, repository name and protocol in the URL.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 6 of the Excel Evidence Log.
3. **Action:** In Git Bash or a terminal, choose a training folder and run git clone <repository-url>.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 7 of the Excel Evidence Log.
4. **Action:** Enter the cloned folder and run git status -sb to confirm the current branch and clean working tree.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 8 of the Excel Evidence Log.
5. **Action:** Run git remote -v and explain why origin normally has both fetch and push URLs.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 9 of the Excel Evidence Log.
6. **Action:** Open the same local repository in GitHub Desktop and locate the Current branch, History and Fetch origin controls.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 10 of the Excel Evidence Log.
7. **Action:** Edit README.md with a project purpose, prerequisites and task list; save without committing.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 11 of the Excel Evidence Log.
8. **Action:** Compare the changed-file view in GitHub Desktop with git status and git diff in Git Bash.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 12 of the Excel Evidence Log.
9. **Action:** Record the remote URL, local folder, current branch and observed file state in Excel.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 13 of the Excel Evidence Log.

#### Acceptance criteria

- [ ] Remote repository exists
- [ ] Local clone has origin
- [ ] CLI and Desktop show the same change
- [ ] Workbook records paths and states

#### Reflection questions

1. Which GitHub object or control was the best fit, and why?
2. What evidence proves the final state rather than only the attempted action?
3. What would you change for an organisation or enterprise environment?

## Domain 02 — Work with GitHub Repositories (10–15%)

Repository structure · templates · files · branches · insights

### Core concepts

- **Repository health:** README, LICENSE, CONTRIBUTING, CODEOWNERS and SECURITY establish trust.
- **Create and organise:** Templates, branches and clear names make repositories repeatable.
- **Manage files:** init, clone, status, diff, add, commit, log, branch, merge, fetch, pull and push.
- **Visibility:** Insights, traffic, contributors, stars and dependency views reveal health.
- **Maintenance:** Archive, transfer, protect and document repositories deliberately.
- **Feature previews:** Test emerging capabilities without confusing preview with GA.

### Lab 03 — Practice Status, Diff, Add, Commit and Log

**Objective:** Move changes deliberately from working tree to staging area to local history and the remote.

**Scenario:** The repository needs small, reviewable commits rather than one uncontrolled upload.

**Deliverable:** A three-commit repository history with selective staging, clear messages and command evidence

**Tools:** Git Bash or terminal, GitHub Desktop, text editor, GitHub.com, Excel command workbook

#### Detailed procedure

1. **Action:** Run git status and classify each file as untracked, modified, staged or unchanged.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 5 of the Excel Evidence Log.
2. **Action:** Make two different changes to README.md and create notes.txt so there are multiple changes to inspect.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 6 of the Excel Evidence Log.
3. **Action:** Run git diff and explain the plus/minus lines, file headers and unstaged scope.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 7 of the Excel Evidence Log.
4. **Action:** Stage only README.md with git add README.md, then run git status again and compare staged versus untracked content.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 8 of the Excel Evidence Log.
5. **Action:** Run git diff --staged and verify exactly what the next commit will contain.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 9 of the Excel Evidence Log.
6. **Action:** Create a focused commit with git commit -m followed by an outcome-based message.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 10 of the Excel Evidence Log.
7. **Action:** Stage notes.txt and use git add -p on a later README change to practise selective hunk staging.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 11 of the Excel Evidence Log.
8. **Action:** Create two more focused commits, then inspect them with git log --oneline --graph --decorate and git show HEAD.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 12 of the Excel Evidence Log.
9. **Action:** Push the commits and verify the same commit IDs and messages on GitHub and in GitHub Desktop History.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 13 of the Excel Evidence Log.
10. **Action:** Complete the Excel command log with actual commands, outputs, resulting states and commit URLs.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 14 of the Excel Evidence Log.

#### Acceptance criteria

- [ ] Three focused commits exist
- [ ] Staged content was reviewed
- [ ] History matches locally and remotely
- [ ] Command log records actual outputs

#### Reflection questions

1. Which GitHub object or control was the best fit, and why?
2. What evidence proves the final state rather than only the attempted action?
3. What would you change for an organisation or enterprise environment?

### Lab 04 — Create Branches and Merge Changes

**Objective:** Use branch pointers to isolate work and merge a completed change into main.

**Scenario:** A navigation improvement must be developed without destabilising the main branch.

**Deliverable:** A feature branch, separate commit history, local merge and readable commit graph

**Tools:** Git Bash or terminal, GitHub Desktop branch visualisation, Excel evidence workbook

#### Detailed procedure

1. **Action:** Run git branch and identify the current branch marker and the relationship between HEAD and the branch name.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 5 of the Excel Evidence Log.
2. **Action:** Create and switch to feature/navigation with git switch -c feature/navigation.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 6 of the Excel Evidence Log.
3. **Action:** Add a Navigation section to README.md, inspect the diff, stage it and commit it on the feature branch.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 7 of the Excel Evidence Log.
4. **Action:** Create a second feature commit so the branch has a visible line of development.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 8 of the Excel Evidence Log.
5. **Action:** Run git log --oneline --graph --all --decorate and interpret the HEAD, main and feature pointers.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 9 of the Excel Evidence Log.
6. **Action:** Switch to main and verify that the feature content is not yet present.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 10 of the Excel Evidence Log.
7. **Action:** Merge feature/navigation into main and classify the result as fast-forward or a merge commit from the output and graph.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 11 of the Excel Evidence Log.
8. **Action:** Delete the merged local feature branch with git branch -d feature/navigation.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 12 of the Excel Evidence Log.
9. **Action:** Push main, compare the graph in GitHub Desktop History and record branch/merge evidence in Excel.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 13 of the Excel Evidence Log.

#### Acceptance criteria

- [ ] Feature work is isolated
- [ ] Merge result is explained
- [ ] Graph shows the expected pointers
- [ ] Merged branch is safely deleted

#### Reflection questions

1. Which GitHub object or control was the best fit, and why?
2. What evidence proves the final state rather than only the attempted action?
3. What would you change for an organisation or enterprise environment?

### Lab 05 — Synchronise with Fetch, Pull and Push

**Objective:** Distinguish remote-tracking updates from working-branch integration and outbound publication.

**Scenario:** A teammate changed the remote README while the learner was working locally.

**Deliverable:** A synchronised local and remote repository with tracking-branch evidence

**Tools:** Git Bash or terminal, GitHub.com, GitHub Desktop Fetch/Pull/Push controls, Excel workbook

#### Detailed procedure

1. **Action:** Run git remote -v and git branch -vv; identify origin, the current branch and its upstream tracking branch.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 5 of the Excel Evidence Log.
2. **Action:** Edit README.md directly on GitHub to simulate a teammate commit and record its remote commit ID.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 6 of the Excel Evidence Log.
3. **Action:** Run git fetch origin and explain why the working files do not change even though origin/main advances.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 7 of the Excel Evidence Log.
4. **Action:** Use git log HEAD..origin/main --oneline and git diff HEAD..origin/main to inspect the incoming commit before integration.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 8 of the Excel Evidence Log.
5. **Action:** Run git pull --ff-only origin main and confirm the working branch advances without an unexpected merge commit.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 9 of the Excel Evidence Log.
6. **Action:** Create a new local branch, make and commit one change, then push it with git push -u origin <branch-name>.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 10 of the Excel Evidence Log.
7. **Action:** Run git branch -vv again and explain the new upstream relationship and ahead/behind indicators.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 11 of the Excel Evidence Log.
8. **Action:** Use GitHub Desktop to Fetch origin, inspect History and compare the GUI state with git status -sb.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 12 of the Excel Evidence Log.
9. **Action:** Record fetch, pull and push effects separately in the Excel command/decision log.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 13 of the Excel Evidence Log.

#### Acceptance criteria

- [ ] Fetch is distinguished from pull
- [ ] Incoming commit is inspected
- [ ] Upstream tracking is verified
- [ ] Local and remote histories match

#### Reflection questions

1. Which GitHub object or control was the best fit, and why?
2. What evidence proves the final state rather than only the attempted action?
3. What would you change for an organisation or enterprise environment?

### Lab 06 — Resolve a Merge Conflict and Recover Safely

**Objective:** Diagnose conflict markers, complete a merge and choose a safe recovery command for common mistakes.

**Scenario:** Two contributors changed the same README sentence and Git cannot decide which version to keep.

**Deliverable:** A resolved merge conflict plus a tested restore, unstage and revert decision record

**Tools:** Git Bash or terminal, GitHub.com, GitHub Desktop conflict helper, text editor, Excel workbook

#### Detailed procedure

1. **Action:** Change one selected README sentence locally but do not push it yet.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 5 of the Excel Evidence Log.
2. **Action:** Change the same sentence differently on GitHub and commit the remote edit.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 6 of the Excel Evidence Log.
3. **Action:** Commit the local version, then run git pull and observe the conflict message without using a destructive reset.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 7 of the Excel Evidence Log.
4. **Action:** Run git status and identify the unmerged path and the merge currently in progress.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 8 of the Excel Evidence Log.
5. **Action:** Open README.md, locate the conflict markers and explain the current, separator and incoming sections.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 9 of the Excel Evidence Log.
6. **Action:** Resolve the sentence deliberately, remove all markers, stage README.md and complete the merge commit.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 10 of the Excel Evidence Log.
7. **Action:** Push the resolved history and verify both original commits plus the resolution in the graph.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 11 of the Excel Evidence Log.
8. **Action:** Create a harmless unstaged edit and practise git restore; stage another harmless edit and practise git restore --staged.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 12 of the Excel Evidence Log.
9. **Action:** Create and push a harmless commit, then reverse it safely with git revert <commit> and push the revert.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 13 of the Excel Evidence Log.
10. **Action:** Record the conflict cause, resolution decision and why restore, restore --staged and revert affect different states.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 14 of the Excel Evidence Log.

#### Acceptance criteria

- [ ] Conflict markers are removed
- [ ] Merge completes without lost history
- [ ] Recovery commands are distinguished
- [ ] Resolution and revert are evidenced

#### Reflection questions

1. Which GitHub object or control was the best fit, and why?
2. What evidence proves the final state rather than only the attempted action?
3. What would you change for an organisation or enterprise environment?

## Domain 03 — Collaborate Using GitHub (10–15%)

Issues · pull requests · discussions · notifications · Pages

### Core concepts

- **Choose the right object:** Issue for tracked work, discussion for conversation, PR for proposed change.
- **Traceability:** Closing keywords link PRs to issues and preserve decision context.
- **Review:** Comments, suggestions, approvals and required reviewers protect quality.
- **Triage:** Labels, assignments, filters, templates and notifications keep work actionable.
- **Share knowledge:** Gists, Wikis and Pages publish snippets, documentation and sites.
- **Fork workflow:** Fork, branch, change and upstream PR enable external contribution.

### Lab 07 — Open a Pull Request and Complete Code Review

**Objective:** Connect command-line branch work to a traceable pull request, review and merge.

**Scenario:** A learner onboarding checklist requires peer review and issue traceability before release.

**Deliverable:** A linked issue, pushed branch, reviewed pull request, controlled merge and local clean-up

**Tools:** Git Bash, GitHub pull requests, GitHub Desktop, Excel evidence workbook

#### Detailed procedure

1. **Action:** Create an issue describing the onboarding-checklist improvement and its acceptance criteria.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 5 of the Excel Evidence Log.
2. **Action:** Create feat/onboarding-checklist, make a focused change and commit it after reviewing git diff --staged.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 6 of the Excel Evidence Log.
3. **Action:** Push the branch with -u and verify the upstream tracking relationship.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 7 of the Excel Evidence Log.
4. **Action:** Open a pull request whose body uses Closes #<issue-number> and explains verification evidence.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 8 of the Excel Evidence Log.
5. **Action:** Inspect the Commits, Checks and Files changed views; request a review and leave one constructive comment.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 9 of the Excel Evidence Log.
6. **Action:** Apply the feedback in a new local commit and push it; verify the existing pull request updates automatically.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 10 of the Excel Evidence Log.
7. **Action:** Merge only after review/check expectations pass, then delete the remote branch.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 11 of the Excel Evidence Log.
8. **Action:** Switch to main locally, pull with --ff-only, verify the linked issue closed and delete the local branch.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 12 of the Excel Evidence Log.
9. **Action:** Capture issue, PR, review, check, merge and clean-up evidence in Excel.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 13 of the Excel Evidence Log.

#### Acceptance criteria

- [ ] PR links to issue
- [ ] Review changes the branch
- [ ] Main is refreshed locally
- [ ] Both branch copies are cleaned up

#### Reflection questions

1. Which GitHub object or control was the best fit, and why?
2. What evidence proves the final state rather than only the attempted action?
3. What would you change for an organisation or enterprise environment?

### Lab 08 — Coordinate Work with Issues, Discussions and Pages

**Objective:** Choose and configure the right collaboration object for work, knowledge and publishing.

**Scenario:** Northstar needs structured bug intake, a Q&A area and a lightweight project site.

**Deliverable:** Issue form, triaged issue, Q&A discussion, notification plan and GitHub Pages site

**Tools:** Issues, Discussions, notifications, Gists, Wikis, GitHub Pages, Excel workbook

#### Detailed procedure

1. **Action:** Create labels for bug, documentation, priority-high and good-first-issue.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 5 of the Excel Evidence Log.
2. **Action:** Create an issue template or issue form for reproducible bugs.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 6 of the Excel Evidence Log.
3. **Action:** Open a sample issue, assign it, label it and add it to a milestone.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 7 of the Excel Evidence Log.
4. **Action:** Enable Discussions and open a Q&A discussion with a clear title and accepted-answer plan.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 8 of the Excel Evidence Log.
5. **Action:** Configure repository watch settings and explain Participating and @mentions notifications.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 9 of the Excel Evidence Log.
6. **Action:** Create a public or secret gist and compare it with a repository Wiki page.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 10 of the Excel Evidence Log.
7. **Action:** Create docs/index.md on a branch, commit it and publish GitHub Pages from the selected branch/folder.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 11 of the Excel Evidence Log.
8. **Action:** Verify the published Pages URL and record visibility implications.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 12 of the Excel Evidence Log.
9. **Action:** Record URLs, screenshots and the object-selection rationale in Excel.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 13 of the Excel Evidence Log.

#### Acceptance criteria

- [ ] Issue is triaged
- [ ] Discussion is categorised
- [ ] Notification choice is justified
- [ ] Pages URL resolves

#### Reflection questions

1. Which GitHub object or control was the best fit, and why?
2. What evidence proves the final state rather than only the attempted action?
3. What would you change for an organisation or enterprise environment?

## Domain 04 — Apply Modern Development Practices (10–15%)

Actions · Copilot · Codespaces · dev containers · github.dev

### Core concepts

- **GitHub Actions:** Events trigger workflows made of jobs, steps, actions and runners.
- **Continuous feedback:** Automated checks shorten the gap between change and evidence.
- **GitHub Copilot:** AI-assisted suggestions, chat, agents and multi-model support accelerate work.
- **Plan differences:** Individual, Business and Enterprise plans add progressively stronger governance.
- **Codespaces:** Cloud development environments standardise compute and dependencies.
- **github.dev:** A lightweight browser editor; Codespaces provides a full runtime and terminal.

### Lab 09 — Build and Diagnose a GitHub Actions Check

**Objective:** Automate a repeatable pull-request validation and use run evidence to diagnose failure.

**Scenario:** Every documentation pull request must prove that README.md and SECURITY.md exist.

**Deliverable:** A pull-request Actions workflow with successful and failed run evidence

**Tools:** GitHub Actions, YAML, Git Bash, workflow logs, Excel workbook

#### Detailed procedure

1. **Action:** Inspect Actions workflow, event, job, step, action and runner relationships.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 5 of the Excel Evidence Log.
2. **Action:** Create .github/workflows/validate.yml on a branch with pull_request and workflow_dispatch triggers.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 6 of the Excel Evidence Log.
3. **Action:** Add checkout and shell-validation steps for README.md and SECURITY.md.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 7 of the Excel Evidence Log.
4. **Action:** Commit and push the workflow branch, then open a pull request to trigger the run.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 8 of the Excel Evidence Log.
5. **Action:** Inspect the run, job and step logs and record the commit SHA that the run evaluated.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 9 of the Excel Evidence Log.
6. **Action:** Deliberately change the validation condition in a safe branch to produce one failed run.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 10 of the Excel Evidence Log.
7. **Action:** Use the log evidence to correct the workflow and push a new commit.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 11 of the Excel Evidence Log.
8. **Action:** Verify the pull request updates to a passing check and capture both run URLs.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 12 of the Excel Evidence Log.
9. **Action:** Record trigger, job, failing step, diagnosis, correction and final status in Excel.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 13 of the Excel Evidence Log.

#### Acceptance criteria

- [ ] Workflow triggers on PR
- [ ] Failure is diagnosed from logs
- [ ] Corrected run passes
- [ ] Run URLs and SHAs are captured

#### Reflection questions

1. Which GitHub object or control was the best fit, and why?
2. What evidence proves the final state rather than only the attempted action?
3. What would you change for an organisation or enterprise environment?

### Lab 10 — Compare Codespaces, github.dev and Copilot

**Objective:** Choose an appropriate cloud editing environment and verify AI-assisted output.

**Scenario:** A distributed contributor needs a consistent environment for a small documentation automation task.

**Deliverable:** A dev-container configuration, environment comparison and verified Copilot-assisted change

**Tools:** Codespaces, dev containers, github.dev, GitHub Copilot or trainer demonstration, Excel workbook

#### Detailed procedure

1. **Action:** Open the repository in github.dev and record which editing, source-control and terminal capabilities are available.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 5 of the Excel Evidence Log.
2. **Action:** Create .devcontainer/devcontainer.json from an appropriate template or instructor-provided base.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 6 of the Excel Evidence Log.
3. **Action:** Commit the configuration on a branch and create a Codespace from that branch.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 7 of the Excel Evidence Log.
4. **Action:** Verify the terminal, repository branch, runtime and installed tools inside the Codespace.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 8 of the Excel Evidence Log.
5. **Action:** Compare github.dev, Codespaces and a local Git Bash environment against editing, terminal, runtime and persistence needs.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 9 of the Excel Evidence Log.
6. **Action:** Use Copilot or the trainer demonstration to explain or improve one small validation script.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 10 of the Excel Evidence Log.
7. **Action:** Review the proposed output for correctness, security and fit; change at least one item based on human verification.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 11 of the Excel Evidence Log.
8. **Action:** Commit the verified change, push it and capture environment plus AI-review evidence in Excel.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 12 of the Excel Evidence Log.

#### Acceptance criteria

- [ ] Dev container is valid
- [ ] Environment choice is justified
- [ ] AI output is independently checked
- [ ] Verified change is committed

#### Reflection questions

1. Which GitHub object or control was the best fit, and why?
2. What evidence proves the final state rather than only the attempted action?
3. What would you change for an organisation or enterprise environment?

## Domain 05 — Manage Projects with GitHub (5–10%)

Projects · views · fields · workflows · milestones · insights

### Core concepts

- **One data model:** Issues, PRs and draft items can be viewed as table, board or roadmap.
- **Fields:** Status, iteration, priority and custom fields turn work into structured data.
- **Automation:** Built-in workflows update status as items open, close or merge.
- **Planning:** Milestones and iterations express target outcomes and timeboxes.
- **Communication:** Assignees and saved replies make ownership and responses consistent.
- **Insights:** Charts expose flow, workload, progress and bottlenecks.

### Lab 11 — Plan and Track a Release with GitHub Projects

**Objective:** Coordinate scope, ownership, timing and progress for a release.

**Scenario:** The CourseTrack Pro team needs one view of features, defects and release readiness.

**Deliverable:** A GitHub Project with table, board and roadmap views plus fields, workflows and insights

**Tools:** GitHub Projects, issues, milestones, labels, saved replies, Excel workbook

#### Detailed procedure

1. **Action:** Create a project named CourseTrack Pro Release 1.1.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 5 of the Excel Evidence Log.
2. **Action:** Add existing issues and pull requests and create two draft planning items.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 6 of the Excel Evidence Log.
3. **Action:** Create Status, Priority, Iteration and Target date fields.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 7 of the Excel Evidence Log.
4. **Action:** Configure table, board and roadmap views for different stakeholder questions.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 8 of the Excel Evidence Log.
5. **Action:** Group or slice one view by owner, status or priority.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 9 of the Excel Evidence Log.
6. **Action:** Configure a built-in workflow that moves closed items to Done.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 10 of the Excel Evidence Log.
7. **Action:** Create a milestone and associate the release issues or pull requests.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 11 of the Excel Evidence Log.
8. **Action:** Create an insight chart and interpret one bottleneck or workload imbalance.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 12 of the Excel Evidence Log.
9. **Action:** Export the release inventory and observations into the Excel workbook.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 13 of the Excel Evidence Log.

#### Acceptance criteria

- [ ] Three views answer different questions
- [ ] Fields are populated
- [ ] Workflow is enabled
- [ ] Insight is interpreted

#### Reflection questions

1. Which GitHub object or control was the best fit, and why?
2. What evidence proves the final state rather than only the attempted action?
3. What would you change for an organisation or enterprise environment?

## Domain 06 — Understand Privacy, Security and Administration (10–15%)

2FA · passkeys · roles · visibility · rulesets · EMU · policy

### Core concepts

- **Secure identity:** 2FA and passkeys reduce account-takeover risk.
- **Least privilege:** Repository and organisation roles should match responsibility.
- **Visibility:** Public, private and internal determine who can discover and access work.
- **Protected change:** Rulesets, branch protection, required reviews and checks guard critical branches.
- **Enterprise control:** EMUs and organisation policies centralise identity and Copilot governance.
- **Secure supply chain:** Dependabot, code scanning and secret scanning identify different risks.

### Lab 12 — Secure and Administer a Repository

**Objective:** Apply identity, access, branch and supply-chain controls to a repository.

**Scenario:** The release repository must prevent unsafe changes and surface security findings early.

**Deliverable:** A repository security baseline with access rationale, ruleset design and scanning evidence

**Tools:** Security settings, Dependabot, code scanning, secret scanning concepts, roles, rulesets, Excel workbook

#### Detailed procedure

1. **Action:** Confirm repository visibility and explain public, private and internal visibility boundaries.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 5 of the Excel Evidence Log.
2. **Action:** Review collaborator or team roles and apply least-privilege reasoning to sample personas.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 6 of the Excel Evidence Log.
3. **Action:** Design or configure a main-branch ruleset requiring a pull request and status checks.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 7 of the Excel Evidence Log.
4. **Action:** Enable the dependency graph and Dependabot alerts where available.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 8 of the Excel Evidence Log.
5. **Action:** Configure Dependabot version updates using .github/dependabot.yml on a branch and review through a pull request.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 9 of the Excel Evidence Log.
6. **Action:** Enable default code scanning setup or review the instructor demonstration.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 10 of the Excel Evidence Log.
7. **Action:** Review secret-scanning and push-protection behaviour without committing a real secret.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 11 of the Excel Evidence Log.
8. **Action:** Compare organisation-owned accounts, Enterprise Managed Users and personal accounts.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 12 of the Excel Evidence Log.
9. **Action:** Record control, threat, evidence, owner and residual risk in Excel.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 13 of the Excel Evidence Log.

#### Acceptance criteria

- [ ] Least privilege is justified
- [ ] Branch rule is documented
- [ ] Security features are distinguished
- [ ] No real secret is used

#### Reflection questions

1. Which GitHub object or control was the best fit, and why?
2. What evidence proves the final state rather than only the attempted action?
3. What would you change for an organisation or enterprise environment?

## Domain 07 — Explore the GitHub Community (5–10%)

Open source · Sponsors · Marketplace · InnerSource · discovery

### Core concepts

- **Open source:** Shared licences and transparent collaboration compound public value.
- **Healthy contribution:** CONTRIBUTING, codes of conduct and issue templates set expectations.
- **Sustainability:** GitHub Sponsors helps fund maintainers and projects.
- **Discovery:** Follow users and organisations; use topics, stars and search to find work.
- **Marketplace:** Apps and Actions extend GitHub workflows.
- **InnerSource:** Open-source practices improve reuse and collaboration inside an organisation.

### Lab 13 — Contribute through a Fork and Explore the Community

**Objective:** Apply a safe fork contribution workflow and evaluate healthy community signals.

**Scenario:** A learner will propose a small documentation improvement to a training repository.

**Deliverable:** A fork, upstream remote, contribution branch and community-health evaluation

**Tools:** Forks, Git Bash, pull requests, licences, Sponsors, Marketplace, topics, Excel workbook

#### Detailed procedure

1. **Action:** Select the approved training repository and read its README, licence, CONTRIBUTING and code of conduct.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 5 of the Excel Evidence Log.
2. **Action:** Fork the repository and clone the learner-owned fork.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 6 of the Excel Evidence Log.
3. **Action:** Run git remote -v, add the original repository as upstream and verify origin versus upstream.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 7 of the Excel Evidence Log.
4. **Action:** Fetch upstream and create docs/improve-guide from the intended upstream branch.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 8 of the Excel Evidence Log.
5. **Action:** Make a small documentation improvement, review it, commit it and push the branch to origin.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 9 of the Excel Evidence Log.
6. **Action:** Open a pull request to upstream or stop before submission if the exercise repository requires trainer approval.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 10 of the Excel Evidence Log.
7. **Action:** Explore topics, stars, followers, organisations, GitHub Sponsors and Marketplace.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 11 of the Excel Evidence Log.
8. **Action:** Evaluate the repository's licence, contribution guidance, responsiveness and sustainability signals.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 12 of the Excel Evidence Log.
9. **Action:** Explain how InnerSource reuses open-source practices behind organisational access controls.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 13 of the Excel Evidence Log.
10. **Action:** Record remotes, branch, PR/draft URL and community evaluation in Excel.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 14 of the Excel Evidence Log.

#### Acceptance criteria

- [ ] Origin/upstream are distinguished
- [ ] Contribution follows project guidance
- [ ] Branch is published to the fork
- [ ] Community signals are evaluated

#### Reflection questions

1. Which GitHub object or control was the best fit, and why?
2. What evidence proves the final state rather than only the attempted action?
3. What would you change for an organisation or enterprise environment?

### Lab 14 — Build a GH-900 Readiness Plan

**Objective:** Use evidence and weighted scores to close exam-readiness gaps by domain.

**Scenario:** The learner has completed the practical work and needs a targeted final revision plan.

**Deliverable:** A weighted GH-900 readiness dashboard and two-day revision plan

**Tools:** Official Microsoft practice assessment, Tertiary practice exam, Excel readiness dashboard

#### Detailed procedure

1. **Action:** Complete the official Microsoft practice assessment under timed, distraction-free conditions.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 5 of the Excel Evidence Log.
2. **Action:** Complete the Tertiary practice exam and record the date, mode and total score.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 6 of the Excel Evidence Log.
3. **Action:** Enter each domain score in the Excel Exam Readiness sheet.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 7 of the Excel Evidence Log.
4. **Action:** Review the weighted priority calculation and identify the top three revision domains.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 8 of the Excel Evidence Log.
5. **Action:** Link each weak objective to a relevant slide, Learner Guide section and lab evidence item.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 9 of the Excel Evidence Log.
6. **Action:** Redo at least one command or configuration task from each priority domain without copying the previous procedure.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 10 of the Excel Evidence Log.
7. **Action:** Write a two-day study plan with specific objectives, activities and retest times.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 11 of the Excel Evidence Log.
8. **Action:** Confirm the booking, personal Microsoft account, accepted ID and exam-environment requirements.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 12 of the Excel Evidence Log.
9. **Action:** Schedule the next timed practice only after targeted revision and record the new result.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 13 of the Excel Evidence Log.

#### Acceptance criteria

- [ ] Domain scores are entered
- [ ] Priorities use weighted gaps
- [ ] Study plan links to hands-on evidence
- [ ] Exam-day requirements are confirmed

#### Reflection questions

1. Which GitHub object or control was the best fit, and why?
2. What evidence proves the final state rather than only the attempted action?
3. What would you change for an organisation or enterprise environment?

## Exam preparation

- Exam: GH-900 GitHub Foundations
- Fee: US$99 (regional pricing may apply)
- Assessment time: 100 minutes
- Official credential page: https://learn.microsoft.com/en-us/credentials/certifications/github-foundations/
- Tertiary practice exam: https://exams.tertiaryinfotech.com/practice-exams/github/github-foundations

Use the Lab 14 Exam Readiness sheet to enter practice scores. Prioritise domains with both high weighting and a large score gap. Retake practice only after targeted revision.

## Glossary

- **Repository:** A version-controlled project and its history.
- **Working tree:** The checked-out files that you can edit.
- **Staging area / index:** The selected content prepared for the next commit.
- **Commit:** A named snapshot with author, time, message, tree and parent reference.
- **HEAD:** The reference that identifies the currently checked-out commit or branch.
- **Branch:** A movable pointer to a line of commits.
- **Remote-tracking branch:** A local reference such as origin/main that records the last fetched remote state.
- **Fetch:** Update remote-tracking references without integrating them into the current branch.
- **Pull:** Fetch remote work and integrate it into the current branch.
- **Push:** Publish local commits to a remote branch.
- **Merge conflict:** A change overlap that requires a person to choose the final content.
- **Pull request:** A proposal to merge one branch into another with review context.
- **Issue:** A tracked unit of work, feedback or defect.
- **Workflow:** An event-driven GitHub Actions automation definition.
- **Runner:** The machine that executes an Actions job.
- **Ruleset:** A centrally managed set of repository or branch rules.
- **Fork:** A repository copy under another account for independent contribution.
- **InnerSource:** Open-source collaboration practices applied within an organisation.
