# Lab 12 — Secure and Administer a Repository

**Exam domain:** Understand Privacy, Security and Administration (10–15%)

**Objective:** Apply identity, access, branch and supply-chain controls to a repository.

## Scenario

The release repository must prevent unsafe changes and surface security findings early.

## Deliverable

A repository security baseline with access rationale, ruleset design and scanning evidence

**Tools:** Security settings, Dependabot, code scanning, secret scanning concepts, roles, rulesets, Excel workbook

## Detailed procedure

1. Confirm repository visibility and explain public, private and internal visibility boundaries.
2. Review collaborator or team roles and apply least-privilege reasoning to sample personas.
3. Design or configure a main-branch ruleset requiring a pull request and status checks.
4. Enable the dependency graph and Dependabot alerts where available.
5. Configure Dependabot version updates using .github/dependabot.yml on a branch and review through a pull request.
6. Enable default code scanning setup or review the instructor demonstration.
7. Review secret-scanning and push-protection behaviour without committing a real secret.
8. Compare organisation-owned accounts, Enterprise Managed Users and personal accounts.
9. Record control, threat, evidence, owner and residual risk in Excel.

## Evidence workbook

Open `Lab-12-Evidence-Starter.xlsx` before you begin. Record every action, result, URL or screenshot reference, status, and reviewer note. The completed workbook is a worked example only; replace sample URLs with your own evidence.

## Acceptance criteria

- [ ] Least privilege is justified
- [ ] Branch rule is documented
- [ ] Security features are distinguished
- [ ] No real secret is used

## Completion evidence

Submit the completed Excel workbook together with any screenshots requested by the trainer. Never paste passwords, personal access tokens, private keys, recovery codes, or real secrets into the workbook.
