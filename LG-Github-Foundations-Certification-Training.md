# GitHub Foundations Certification Training — Learner Guide

**Course Code:** TGS-2025053207  |  **Version:** v2.0  |  **Release date:** 15 August 2026

## Course learning outcomes

- LO1: Analyze GitHub components and coordinate release scheduling with collaborators to align processes.
- LO2: Select appropriate Git scripts for integrating and deploying software products.
- LO3: Configure software products and deploy releases using Git configuration tests.
- LO4: Diagnose issues identified during GitHub configuration testing by interpreting configuration test results.
- LO5: Identify potential improvements to software configuration, deployment processes, and code elements.
- LO6: Implement modifications to software products and processes for improved functionality.

## GH-900 exam blueprint

Exam blueprint current as of January 2026; Microsoft Learn page updated 19 February 2026.

- **Domain 01 — Understand Git and GitHub Basics (25–30%)**: Version control · Git · GitHub · accounts · GitHub Flow · Markdown
- **Domain 02 — Work with GitHub Repositories (10–15%)**: Repository structure · templates · files · branches · insights
- **Domain 03 — Collaborate Using GitHub (10–15%)**: Issues · pull requests · discussions · notifications · Pages
- **Domain 04 — Apply Modern Development Practices (10–15%)**: Actions · Copilot · Codespaces · dev containers · github.dev
- **Domain 05 — Manage Projects with GitHub (5–10%)**: Projects · views · fields · workflows · milestones · insights
- **Domain 06 — Understand Privacy, Security and Administration (10–15%)**: 2FA · passkeys · roles · visibility · rulesets · EMU · policy
- **Domain 07 — Explore the GitHub Community (5–10%)**: Open source · Sponsors · Marketplace · InnerSource · discovery

## Source and safety notes

This guide uses the current Microsoft Learn GH-900 study guide, GitHub documentation, GitHub Learn, GitHub Education resources, the approved course page, and useful coverage retained from the previous 458-slide deck. GitHub interfaces change; use feature names and purpose as the stable reference.

Never place passwords, personal access tokens, SSH private keys, recovery codes, API keys, or real secrets in a repository, screenshot, assessment, or Excel workbook.

## Domain 01 — Understand Git and GitHub Basics (25–30%)

Version control · Git · GitHub · accounts · GitHub Flow · Markdown

### Core concepts

- **Version control:** History, traceability, rollback and safe parallel work.
- **Git vs GitHub:** Distributed version control locally; collaboration platform in the cloud.
- **Core objects:** Repository, working tree, staging area, commit, branch, remote and tag.
- **GitHub Flow:** Branch → commit → pull request → review → merge → deploy.
- **Account choices:** Personal accounts, organisations and enterprises solve different governance needs.
- **Communication:** Markdown, GitHub Desktop and Mobile make work visible and accessible.

### Lab 01 — Create a GitHub Account and First Repository

**Objective:** Build a secure personal profile and a repository that communicates clearly.

**Scenario:** Northstar Learning needs a public onboarding repository for a small course team.

**Deliverable:** A secured GitHub account, profile checklist and first repository with Markdown README

**Tools:** GitHub.com, Markdown, account security settings, Excel evidence workbook

#### Detailed procedure

1. **Action:** Sign in or create a personal GitHub account using a professional username.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 5 of the Excel Evidence Log.
2. **Action:** Review the public profile and set only the name, bio and links you intend to disclose.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 6 of the Excel Evidence Log.
3. **Action:** Open Password and authentication; enable 2FA or record the instructor demonstration if policy prevents changes.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 7 of the Excel Evidence Log.
4. **Action:** Create a public repository named northstar-onboarding with a README and .gitignore.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 8 of the Excel Evidence Log.
5. **Action:** Edit README.md using headings, lists, emphasis, links, a table and a task list.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 9 of the Excel Evidence Log.
6. **Action:** Commit the README change with a concise, outcome-based commit message.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 10 of the Excel Evidence Log.
7. **Action:** Inspect the commit history and identify author, timestamp, commit ID and changed file.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 11 of the Excel Evidence Log.
8. **Action:** Record repository URL, commit ID, security evidence and reflections in the Excel workbook.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 12 of the Excel Evidence Log.

#### Acceptance criteria

- [ ] Repository opens publicly
- [ ] README renders correctly
- [ ] Commit is visible in history
- [ ] Workbook contains evidence links

#### Reflection questions

1. Which GitHub object or control was the best fit, and why?
2. What evidence proves the final state rather than only the attempted action?
3. What would you change for an organisation or enterprise environment?

## Domain 02 — Work with GitHub Repositories (10–15%)

Repository structure · templates · files · branches · insights

### Core concepts

- **Repository health:** README, LICENSE, CONTRIBUTING, CODEOWNERS and SECURITY establish trust.
- **Create and organise:** Templates, branches and clear names make repositories repeatable.
- **Manage files:** Create, upload, clone, commit, push, pull and inspect history.
- **Visibility:** Insights, traffic, contributors, stars and dependency views reveal health.
- **Maintenance:** Archive, transfer, protect and document repositories deliberately.
- **Feature previews:** Test emerging capabilities without confusing preview with GA.

### Lab 02 — Clone, Commit and Maintain a Healthy Repository

**Objective:** Use Git locally and add the recommended repository community files.

**Scenario:** The team wants every workstation to contribute through a consistent local Git workflow.

**Deliverable:** A local clone with README, LICENSE, CONTRIBUTING, CODEOWNERS and SECURITY files

**Tools:** Git CLI, GitHub.com, text editor or VS Code, Excel evidence workbook

#### Detailed procedure

1. **Action:** Install or open Git and confirm the version with git --version.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 5 of the Excel Evidence Log.
2. **Action:** Configure user.name and a verified or GitHub no-reply user.email.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 6 of the Excel Evidence Log.
3. **Action:** Clone the Lab 1 repository and enter its working directory.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 7 of the Excel Evidence Log.
4. **Action:** Create LICENSE, CONTRIBUTING.md, SECURITY.md and .github/CODEOWNERS files.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 8 of the Excel Evidence Log.
5. **Action:** Use git status and git diff to inspect untracked and modified content.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 9 of the Excel Evidence Log.
6. **Action:** Stage only the intended files, commit them, and inspect the commit with git show.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 10 of the Excel Evidence Log.
7. **Action:** Push to origin and verify the repository files on GitHub.com.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 11 of the Excel Evidence Log.
8. **Action:** Use the Insights and Dependency graph areas to identify available maintenance information.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 12 of the Excel Evidence Log.
9. **Action:** Log each command, output and verification URL in the Excel workbook.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 13 of the Excel Evidence Log.

#### Acceptance criteria

- [ ] Clone has an origin remote
- [ ] Recommended files are committed
- [ ] Push is visible on GitHub
- [ ] Command log is complete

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

### Lab 03 — Branch, Pull Request and Code Review Workflow

**Objective:** Collaborate through a traceable GitHub Flow with review evidence.

**Scenario:** A teammate requests a clearer learner onboarding checklist without changing main directly.

**Deliverable:** A feature branch, linked pull request, review conversation and clean merge

**Tools:** Git CLI, GitHub pull requests, branch rules demonstration, Excel evidence workbook

#### Detailed procedure

1. **Action:** Create an issue describing the onboarding-checklist improvement and its acceptance criteria.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 5 of the Excel Evidence Log.
2. **Action:** Create and switch to a branch named feat/onboarding-checklist.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 6 of the Excel Evidence Log.
3. **Action:** Edit README.md, then inspect, stage and commit the change.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 7 of the Excel Evidence Log.
4. **Action:** Push the branch and open a pull request whose body uses Closes #<issue-number>.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 8 of the Excel Evidence Log.
5. **Action:** Compare base and head branches; inspect the Files changed view.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 9 of the Excel Evidence Log.
6. **Action:** Request a review, leave a constructive comment and apply one suggested improvement.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 10 of the Excel Evidence Log.
7. **Action:** Approve or record the instructor review, merge the PR, and delete the branch.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 11 of the Excel Evidence Log.
8. **Action:** Verify that the linked issue closed and that main contains the final commit.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 12 of the Excel Evidence Log.
9. **Action:** Capture PR, review, merge and issue-closure evidence in Excel.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 13 of the Excel Evidence Log.

#### Acceptance criteria

- [ ] PR links to issue
- [ ] Review evidence exists
- [ ] Merged change is on main
- [ ] Issue closes automatically

#### Reflection questions

1. Which GitHub object or control was the best fit, and why?
2. What evidence proves the final state rather than only the attempted action?
3. What would you change for an organisation or enterprise environment?

### Lab 04 — Coordinate Work with Issues, Discussions and Pages

**Objective:** Choose and configure the right collaboration object for work, knowledge and publishing.

**Scenario:** Northstar needs structured bug intake, a Q&A area and a lightweight project site.

**Deliverable:** Issue form, labelled issue, discussion, notification plan, gist/wiki comparison and GitHub Pages site

**Tools:** Issues, Discussions, notifications, Gists, Wikis, GitHub Pages, Excel evidence workbook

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
7. **Action:** Create docs/index.md and enable GitHub Pages from the selected branch/folder.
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

### Lab 05 — Automate and Develop with Actions, Codespaces and Copilot

**Objective:** Use modern GitHub services to automate checks and standardise development.

**Scenario:** Every pull request needs a repeatable validation check in a consistent environment.

**Deliverable:** A simple Actions workflow, dev-container configuration and tool-choice comparison

**Tools:** GitHub Actions, Codespaces, dev containers, github.dev, GitHub Copilot, Excel workbook

#### Detailed procedure

1. **Action:** Open the Actions tab and inspect the workflow template categories and Marketplace actions.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 5 of the Excel Evidence Log.
2. **Action:** Create .github/workflows/validate.yml triggered by pull_request and workflow_dispatch.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 6 of the Excel Evidence Log.
3. **Action:** Add a job that checks out the repository and validates required documentation files.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 7 of the Excel Evidence Log.
4. **Action:** Commit the workflow on a branch and open a pull request to trigger it.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 8 of the Excel Evidence Log.
5. **Action:** Inspect the workflow run, job, step logs, status and re-run controls.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 9 of the Excel Evidence Log.
6. **Action:** Create .devcontainer/devcontainer.json using a suitable base image or template.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 10 of the Excel Evidence Log.
7. **Action:** Compare opening the repository in github.dev with creating a Codespace.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 11 of the Excel Evidence Log.
8. **Action:** Use Copilot or an instructor demonstration to explain or improve one script; verify the result independently.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 12 of the Excel Evidence Log.
9. **Action:** Record triggers, run URL, result, environment choice and AI verification in Excel.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 13 of the Excel Evidence Log.

#### Acceptance criteria

- [ ] Workflow triggers on PR
- [ ] Run evidence is captured
- [ ] dev container is valid
- [ ] AI output is verified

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

### Lab 06 — Plan and Track a Release with GitHub Projects

**Objective:** Coordinate scope, ownership, timing and progress for a release.

**Scenario:** The CourseTrack Pro team needs one view of features, defects and release readiness.

**Deliverable:** A GitHub Project with table, board and roadmap views plus fields, workflows and insights

**Tools:** GitHub Projects, issues, milestones, labels, saved replies, Excel evidence workbook

#### Detailed procedure

1. **Action:** Create a project named CourseTrack Pro Release 1.1.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 5 of the Excel Evidence Log.
2. **Action:** Add existing issues and create two draft planning items.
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

### Lab 07 — Secure and Administer a Repository

**Objective:** Apply identity, access, branch and supply-chain controls to a repository.

**Scenario:** The release repository must prevent unsafe changes and surface security findings early.

**Deliverable:** A repository security baseline with access rationale, ruleset design and security scanning evidence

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
5. **Action:** Configure Dependabot version updates using .github/dependabot.yml.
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

### Lab 08 — Contribute to the Community and Prepare for GH-900

**Objective:** Apply a safe contribution workflow and close exam-readiness gaps by domain.

**Scenario:** A learner will contribute documentation upstream and prepare a targeted final revision plan.

**Deliverable:** A fork-based contribution, InnerSource comparison and weighted GH-900 readiness dashboard

**Tools:** Forks, pull requests, Sponsors, Marketplace, topics, following, Excel readiness dashboard

#### Detailed procedure

1. **Action:** Select a safe training repository and read its README, licence, CONTRIBUTING and code of conduct.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 5 of the Excel Evidence Log.
2. **Action:** Fork the repository and identify origin versus upstream.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 6 of the Excel Evidence Log.
3. **Action:** Create a branch, make a small documentation improvement and commit it.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 7 of the Excel Evidence Log.
4. **Action:** Open a pull request to the upstream repository or stop before submission if the exercise repository requires it.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 8 of the Excel Evidence Log.
5. **Action:** Explore topics, stars, followers, organisations, GitHub Sponsors and Marketplace.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 9 of the Excel Evidence Log.
6. **Action:** Explain how InnerSource reuses open-source practices behind organisational access controls.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 10 of the Excel Evidence Log.
7. **Action:** Complete the official Microsoft practice assessment and the Tertiary practice exam.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 11 of the Excel Evidence Log.
8. **Action:** Enter domain scores in Excel; use the weighted chart to identify the top three revision priorities.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 12 of the Excel Evidence Log.
9. **Action:** Write a two-day study plan and confirm the booking, ID and exam-environment requirements.
   - **Why:** This action produces traceable evidence for the scenario and the mapped GH-900 objective.
   - **Record:** Enter the result, URL or screenshot reference, completion status, timestamp, and any reviewer note in row 13 of the Excel Evidence Log.

#### Acceptance criteria

- [ ] Contribution follows project guidance
- [ ] Fork/upstream are distinguished
- [ ] Domain scores are entered
- [ ] Study plan targets gaps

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

Use the Lab 08 Exam Readiness sheet to enter practice scores. Prioritise domains with both high weighting and a large score gap. Retake practice only after targeted revision.

## Glossary

- **Repository:** A version-controlled project and its history.
- **Commit:** A named snapshot with author, time and message.
- **Branch:** A movable pointer to a line of commits.
- **Pull request:** A proposal to merge one branch into another with review context.
- **Issue:** A tracked unit of work, feedback or defect.
- **Workflow:** An event-driven GitHub Actions automation definition.
- **Runner:** The machine that executes an Actions job.
- **Ruleset:** A centrally managed set of repository or branch rules.
- **Fork:** A repository copy under another account for independent contribution.
- **InnerSource:** Open-source collaboration practices applied within an organisation.
