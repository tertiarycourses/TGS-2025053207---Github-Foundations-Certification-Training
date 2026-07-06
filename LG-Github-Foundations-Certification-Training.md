# Learner Guide - Github Foundations Certification Training

## Course Overview

This learner guide supports practical GitHub Foundations certification training. It is designed for learners who want to understand GitHub core features, Git basics, collaboration workflows, project management, modern development practices, security, administration, and the GitHub community.

The Microsoft certification page lists these assessed areas:

1. Understand Git and GitHub basics.
2. Work with GitHub repositories.
3. Collaborate using GitHub.
4. Apply modern development practices.
5. Manage projects with GitHub.
6. Understand privacy, security, and administration.
7. Explore the GitHub community.

## Before You Start

### Recommended Lab Setup

Use:

- A GitHub account.
- Git installed locally.
- Visual Studio Code.
- GitHub Desktop if preferred.
- A browser.
- Optional GitHub CLI.

### Safety Checklist

1. Do not commit passwords, API keys, tokens, private keys, or personal data.
2. Use a training repository.
3. Keep repository visibility private unless the trainer instructs otherwise.
4. Read warnings before deleting branches, repositories, or environments.
5. Use sample content instead of real company code.

### Lab Journal

For every lab, record:

- Repository URL.
- Commands used.
- Screenshots or links.
- Pull request number.
- Issue number.
- Project board changes.
- Security settings changed.
- Lessons learned.

## Learning Outcomes

By the end of the course, you should be able to:

1. Explain Git, GitHub, repositories, commits, branches, and pull requests.
2. Create and configure repositories.
3. Use Git locally to clone, commit, and push changes.
4. Write useful Markdown documentation.
5. Collaborate with issues, labels, milestones, discussions, and pull requests.
6. Use GitHub Projects to plan and track work.
7. Apply basic repository security and administration controls.
8. Explain GitHub Pages, GitHub Actions, and GitHub Packages at a foundational level.
9. Understand open source community files such as license, code of conduct, and contributing guide.
10. Prepare for the GitHub Foundations certification exam.

## Course Flow

### Day 1

| Time | Activity |
| --- | --- |
| 09:00 | Course briefing, account setup, exam overview |
| 09:30 | Lab 01 - GitHub Account and Repository Basics |
| 11:00 | Lab 02 - Git Clone, Commit, Push, and Markdown |
| 13:30 | Lab 03 - Branches, Pull Requests, and Code Review |
| 15:30 | Lab 04 - Issues, Labels, Milestones, and Discussions |
| 17:00 | Day 1 review |

### Day 2

| Time | Activity |
| --- | --- |
| 09:00 | Day 1 recap |
| 09:30 | Lab 05 - GitHub Projects, Planning, and Tracking |
| 11:30 | Lab 06 - Security, Privacy, and Administration |
| 14:00 | Lab 07 - GitHub Pages, Actions, and Packages Basics |
| 15:30 | Lab 08 - Community, Open Source, and Exam Review |
| 17:00 | Final certification readiness checklist |

## Lab 01 Guide - GitHub Account and Repository Basics

### Objectives

- Review the GitHub interface.
- Create a training repository.
- Understand repository visibility and metadata.
- Create a README.

### Steps

1. Sign in to GitHub.
2. Review profile, settings, notifications, and repositories.
3. Create a new repository named `github-foundations-lab`.
4. Choose private visibility unless instructed otherwise.
5. Add a README during repository creation.
6. Review repository tabs: Code, Issues, Pull requests, Actions, Projects, Wiki, Security, Insights, and Settings.
7. Edit the repository description.
8. Add repository topics.
9. Review star, watch, fork, and clone options.
10. Create or update `README.md` with course notes.

### Deliverables

- Training repository.
- README file.
- Repository description and topics.
- Notes on repository tabs.

### Checkpoint

You can explain what a repository is and how visibility affects who can see it.

## Lab 02 Guide - Git Clone, Commit, Push, and Markdown

### Objectives

- Clone a repository.
- Make local changes.
- Commit and push changes.
- Use Markdown.

### Steps

1. Copy the repository clone URL.
2. Clone the repository using Git or GitHub Desktop.
3. Open the repository in Visual Studio Code.
4. Run `git status`.
5. Create a file named `notes.md`.
6. Add headings, bullet lists, links, tables, and code blocks in Markdown.
7. Run `git status` again.
8. Stage the file with `git add notes.md`.
9. Commit with a clear message.
10. Push to GitHub.
11. Refresh the repository page and confirm the file appears.
12. Review commit history.

### Deliverables

- Local clone.
- Markdown notes file.
- Commit history evidence.
- Push verification.

### Checkpoint

You can describe the difference between working directory, staging area, local repository, and remote repository.

## Lab 03 Guide - Branches, Pull Requests, and Code Review

### Objectives

- Create a branch.
- Open a pull request.
- Review and merge changes.
- Understand merge strategies.

### Steps

1. Create a branch named `feature/profile-notes`.
2. Edit `notes.md` or `README.md`.
3. Commit and push the branch.
4. Open a pull request.
5. Add title, description, and checklist.
6. Request a reviewer if another learner is available.
7. Add a review comment or suggestion.
8. Resolve conversation if applicable.
9. Compare merge commit, squash merge, and rebase merge concepts.
10. Merge the pull request.
11. Delete the branch after merge.
12. Review the closed pull request.

### Deliverables

- Feature branch.
- Pull request.
- Review comment.
- Merged change.

### Checkpoint

You can explain how pull requests support collaboration and quality.

## Lab 04 Guide - Issues, Labels, Milestones, and Discussions

### Objectives

- Create and manage issues.
- Use labels, assignees, and milestones.
- Create issue templates.
- Review discussions.

### Steps

1. Enable Issues if needed.
2. Create three issues: bug, task, and enhancement.
3. Add labels.
4. Assign issues to yourself or a teammate.
5. Create a milestone named `Foundations Sprint`.
6. Link issues to the milestone.
7. Create an issue template or use a clear issue body.
8. Link one issue to a pull request.
9. Review GitHub Discussions and when they are useful.
10. Close one issue with a commit or pull request reference.

### Deliverables

- Three issues.
- Labels and milestone.
- Issue template or structured issue body.
- Linked issue and PR evidence.

### Checkpoint

You can explain when to use issues, pull requests, discussions, and milestones.

## Lab 05 Guide - GitHub Projects, Planning, and Tracking

### Objectives

- Create a GitHub Project.
- Add issues and fields.
- Create different views.
- Track work status.

### Steps

1. Create a new GitHub Project.
2. Add existing issues to the project.
3. Add fields such as status, priority, size, and due date.
4. Create a board view.
5. Create a table view.
6. Move issues through statuses.
7. Filter by label or assignee.
8. Link the project from the repository README.
9. Review how projects help planning and reporting.
10. Capture a screenshot or notes.

### Deliverables

- GitHub Project.
- Board and table views.
- Custom fields.
- README project link.

### Checkpoint

You can use GitHub Projects to plan, prioritize, and track work.

## Lab 06 Guide - Security, Privacy, and Administration

### Objectives

- Configure account and repository security.
- Review permissions.
- Protect branches.
- Understand secrets and alerts.

### Steps

1. Review account security settings.
2. Enable or confirm two-factor authentication.
3. Review repository collaborators and permissions.
4. Review organization roles conceptually if using a personal account.
5. Configure branch protection for the default branch where available.
6. Require pull request review before merging where available.
7. Review repository secrets and explain why secrets should not be committed.
8. Review Dependabot alerts and security advisories.
9. Create a `CODEOWNERS` file conceptually or practically.
10. Document repository administration best practices.

### Deliverables

- Security settings notes.
- Branch protection notes.
- Secrets handling notes.
- Administration checklist.

### Checkpoint

You can explain how repository permissions and branch protection reduce risk.

## Lab 07 Guide - GitHub Pages, Actions, and Packages Basics

### Objectives

- Publish a simple GitHub Pages site.
- Understand GitHub Actions workflow basics.
- Review status badges and artifacts.
- Understand GitHub Packages at a high level.

### Steps

1. Create a simple `index.md` or use the README as Pages content.
2. Enable GitHub Pages from the repository settings if permitted.
3. Confirm the Pages URL.
4. Create or review a simple GitHub Actions workflow.
5. Identify workflow trigger, jobs, steps, and runners.
6. Run the workflow.
7. Add a status badge to the README if appropriate.
8. Review artifacts and logs.
9. Review GitHub Packages concepts.
10. Document how Pages, Actions, and Packages fit modern development.

### Deliverables

- GitHub Pages notes or URL.
- Workflow file or workflow review notes.
- Actions run evidence.
- Packages concept notes.

### Checkpoint

You can explain the difference between GitHub Pages, GitHub Actions, and GitHub Packages.

## Lab 08 Guide - Community, Open Source, and Exam Review

### Objectives

- Understand community health files.
- Review open source collaboration.
- Practise certification domain review.
- Build a study plan.

### Steps

1. Add or review a `LICENSE` file.
2. Add or review `CONTRIBUTING.md`.
3. Add or review `CODE_OF_CONDUCT.md`.
4. Add or review issue and pull request templates.
5. Review forks and when they are used.
6. Review stars, watchers, sponsors, and GitHub community concepts.
7. Map each lab to certification assessed areas.
8. Take the official practice assessment if available.
9. Write a weak-topic list.
10. Create a 7-day study plan.

### Deliverables

- Community health checklist.
- Certification domain mapping.
- Weak-topic list.
- Study plan.

### Checkpoint

You can explain how GitHub supports collaboration in private teams and public open source communities.

## Final Readiness Checklist

Before finishing the course, confirm that you can:

- Explain Git and GitHub basics.
- Create and configure repositories.
- Use clone, status, add, commit, push, and pull.
- Write Markdown documentation.
- Create branches and pull requests.
- Use issues, labels, milestones, and discussions.
- Track work with GitHub Projects.
- Explain repository security, permissions, branch protection, and secrets.
- Explain GitHub Pages, Actions, and Packages.
- Explain forks, licenses, contributing guides, and community health files.
