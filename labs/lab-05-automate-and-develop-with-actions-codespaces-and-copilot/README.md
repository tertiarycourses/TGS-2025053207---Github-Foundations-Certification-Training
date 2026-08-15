# Lab 05 — Automate and Develop with Actions, Codespaces and Copilot

**Exam domain:** Apply Modern Development Practices (10–15%)

**Objective:** Use modern GitHub services to automate checks and standardise development.

## Scenario

Every pull request needs a repeatable validation check in a consistent environment.

## Deliverable

A simple Actions workflow, dev-container configuration and tool-choice comparison

**Tools:** GitHub Actions, Codespaces, dev containers, github.dev, GitHub Copilot, Excel workbook

## Detailed procedure

1. Open the Actions tab and inspect the workflow template categories and Marketplace actions.
2. Create .github/workflows/validate.yml triggered by pull_request and workflow_dispatch.
3. Add a job that checks out the repository and validates required documentation files.
4. Commit the workflow on a branch and open a pull request to trigger it.
5. Inspect the workflow run, job, step logs, status and re-run controls.
6. Create .devcontainer/devcontainer.json using a suitable base image or template.
7. Compare opening the repository in github.dev with creating a Codespace.
8. Use Copilot or an instructor demonstration to explain or improve one script; verify the result independently.
9. Record triggers, run URL, result, environment choice and AI verification in Excel.

## Evidence workbook

Open `Lab-05-Evidence-Starter.xlsx` before you begin. Record every action, result, URL or screenshot reference, status, and reviewer note. The completed workbook is a worked example only; replace sample URLs with your own evidence.

## Acceptance criteria

- [ ] Workflow triggers on PR
- [ ] Run evidence is captured
- [ ] dev container is valid
- [ ] AI output is verified

## Completion evidence

Submit the completed Excel workbook together with any screenshots requested by the trainer. Never paste passwords, personal access tokens, private keys, recovery codes, or real secrets into the workbook.
