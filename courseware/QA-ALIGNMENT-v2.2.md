# Courseware QA and Alignment Report - v2.2

## Release identity

- Course: GitHub Foundations Certification Training
- Course code: TGS-2025053207
- Version: v2.2
- Release date: 18 August 2026
- Duration: 2 days / 16 training hours
- Certification: GitHub Foundations (GH-900)

## Revision objective

Version 2.2 answers two requests from the course owner: a substantive **deep dive into Git**, and **closer alignment to the seven GH-900 exam domains** by recovering useful coverage from the superseded 456-slide master trainer deck. The seven-domain structure is unchanged; all new material is slotted into the domain that owns the exam objective. The Git command cheat sheet is now part of the courseware itself - a four-slide appendix in the deck and a grouped command reference in the Learner Guide - in addition to the standalone two-page PDF.

## Source and legacy coverage

The v2.2 revision mined the supplied 456-slide master trainer deck (v1, 16 topics following the older MS Learn GitHub Foundations paths) and redistributed its useful coverage across the current seven-domain blueprint. It also used official Git documentation, GitHub documentation, the Microsoft Learn GH-900 study guide, the supplied `tertiarycourses/githubtutorial` repository and the W3Schools Git tutorial.

The deck follows the seven current exam domains:

1. Understand Git and GitHub basics - 25-30%
2. Work with GitHub repositories - 10-15%
3. Collaborate using GitHub - 10-15%
4. Apply modern development practices - 10-15%
5. Manage projects with GitHub - 5-10%
6. Understand privacy, security and administration - 10-15%
7. Explore the GitHub community - 5-10%

## Git deep-dive added (Domains 01 and 02)

| New teaching slide | Type | Covers |
| --- | --- | --- |
| Git Stores Four Kinds of Object | Native-shape diagram | blob / tree / commit / tag; SHA-1 content addressing; why history cannot be edited silently |
| The Three Trees and What Reset Moves | **New native-shape diagram** | HEAD / index / working tree, with `reset --soft/--mixed/--hard` and `restore` compared by which tree each one moves |
| Merge Keeps History; Rebase Rewrites It | **New native-shape graph diagram** | Two commit graphs from the same work; the never-rebase-shared-history rule; squash-and-merge as the middle path |
| Detached HEAD: What It Is and How to Recover | Native-shape diagram | Attached vs detached pointer state, how you get there, and the `switch -c` / `reflog` recovery path |
| Reset or Revert? Decide by Who Has Seen It | Comparison | Sharing status - not severity - as the deciding question |
| Park Work in Progress with git stash | Framework | push / push -u / list / pop / apply, and the limits of a stash |
| Annotated or Lightweight Tag? | Comparison | Tag object vs bare pointer; what GitHub Releases are built from |
| Move or Repair Single Commits | Framework | `cherry-pick`, `commit --amend`, duplicate risk, verification |
| git reflog Is the Safety Net | Framework | What it records, the ~90-day window, recovery, local-only scope |
| .gitignore Mechanics and Its One Trap | Comparison | Pattern rules, and why already-tracked files need `git rm --cached` |
| Investigate History: log Filters and blame | Framework | `--since`, `--author`, `-- <path>`, `-S` pickaxe, `git blame`, GitHub Blame view |

`GIT_COMMANDS` in `course_data.py` was restructured into six named `COMMAND_GROUPS` and expanded from 26 to **56 commands**, adding stash, tag, cherry-pick, rebase, reset variants, reflog, blame, `rm --cached`, log filters, `cat-file`, `switch -`, `merge --no-ff` and remote/upstream commands. The deck appendix, Learner Guide command reference and standalone cheatsheet PDF all render from this single source.

## Legacy coverage recovered, by domain

| Domain | Slides added |
| --- | --- |
| 01 | Three Account Types Solve Three Problems; GitHub Plans and What They Add (Free personal/org, Pro, Team, Enterprise, billing model); GitHub Mobile and GitHub Desktop; GitHub-Flavored Markdown Essentials; Markdown Features That Are GitHub-Specific (task lists, autolinks, commit links, @mentions, inline HTML, slash commands) |
| 02 | The eleven Git deep-dive slides listed above |
| 03 | Notifications and Subscriptions; Cross-Linking Builds Context Automatically (autolinked references, closing keywords); Find Things: Global vs Context Search; Respond Consistently at Scale (saved replies, templates, labels, @mentions, code review) |
| 04 | Anatomy of a Workflow File; Triggers and Actions Billing; What GitHub Copilot Actually Offers; Copilot Plan Tiers and Interaction; Prompting and Troubleshooting Copilot; The Codespace Lifecycle; Codespaces: Persistence and Personalisation |
| 05 | Projects vs Projects Classic; Fields Turn Work into Data (iteration, grouping, slicing); Insights and Built-in Workflows (current vs historical charts); Project Access and Lifecycle (org/user access, team/repo linking, close vs delete) |
| 06 | The Authentication Landscape (password deprecation, classic vs fine-grained PAT, SSH, deploy keys, Apps); Second Factors and Enterprise Identity (security keys, TOTP, SMS, passkeys, SAML, SCIM, LDAP, team sync, EMU); Permission Levels You Must Recognise (repository, team, organisation, enterprise); Code Scanning with CodeQL (default vs advanced, push/PR/schedule, severity threshold, SARIF); Supply Chain and Secret Protection (dependency graph, three Dependabot features, secret scanning, push protection); Govern the Repository Itself (SECURITY.md, advisories, CODEOWNERS, rulesets, sensitive-data removal) |
| 07 | Find a Project You Can Actually Help (github.com/explore, `/contribute`, good-first-issue labels, search qualifiers); Communicate Intent Before You Code; Sustain the Projects You Depend On (Sponsors, non-financial support, Marketplace); Run an InnerSource Programme (visibility/permission interplay, discoverable repos, templates, measuring success) |

## Scale management

The deck grew from 125 to 150 slides - the top of the 100-150 two-day band. To fund the new teaching content without exceeding the ceiling:

- The two per-lab slides "Lab N Workflow" and "Lab N Acceptance Criteria" were merged into one "Lab N Workflow and Acceptance" slide (-14 slides). Every lab retains its overview slide plus the combined flow-and-criteria slide; no lab content was lost.
- Seven slides made redundant by the new deeper material were removed: Git Objects and Working States, Core Commands: Inspect and Record, Core Commands: Branch Sync and Recover, Choose the Safe Recovery Command (superseded by the three-trees and reset/revert slides), Modern GitHub Platform, Different Controls Different Risks, and the duplicate "What to Prioritise for the Exam" chart (the same chart appears at slide 13).
- The "How the Course Allocates Attention" doughnut chart was removed to make room for the General Trainer template card added during QA remediation; the GH-900 Domain Weightings bar chart at slide 13 carries the same prioritisation message.

No Git deep-dive slide and no domain-alignment slide was cut.

## QA remediation applied

An independent courseware-QA audit was run against the built artifacts. Four findings were accepted and fixed, and two were investigated and dismissed as false positives:

| Finding | Disposition |
| --- | --- |
| Only one About the Trainer profile card | **FIXED** - a blank General Trainer template card (grey "?" avatar, fill-in prompts, completion notice) was added as slide 4, ahead of the named Dr Alfred Ang card at slide 5. The allocation doughnut chart was dropped to hold the deck at 150 |
| The two Assessment Flow diagrams disagreed, and neither named the Assessment Summary Record | **FIXED** - slides 11 and 148 are now identical six-step chevron flows: TRAQOM survey → Assessment attendance → Written Assessment → Case Study → Submit on LMS → Sign Assessment Summary Record |
| README linked the deleted v2.1 deck/PDF and the deleted v2.1 QA report, and stated a 125-slide count | **FIXED** - links repointed to the v2.2 deck, v2.2 PDF and this report; the slide count now reads 150 and the cheatsheet row notes the 56-command coverage |
| Lesson Plan days total 450 instructional minutes, contradicting the 480 summary line | **DISMISSED on the arithmetic - false positive.** Each day is 540 wall minutes minus a 60-minute excluded lunch = 480 instructional minutes; the two 15-minute tea breaks are counted *within* instructional time, which is the documented house standard ("tea breaks counted within"). The auditor subtracted them a second time. The builder asserts `total == 480` per day and that assertion passes. **Separately actioned:** the daily window was moved from 9:00 am-6:00 pm to the house-standard **9:30 am-6:30 pm**; all schedule rows shifted 30 minutes, remain contiguous, and both days still total exactly 480 instructional minutes |
| Cover carries only one logo | **DISMISSED - false positive.** The cover carries the Tertiary Infotech mark plus a full-bleed course-branded GitHub Foundations hero image, which the text-extraction check read as background rather than as the course visual. This is the established v2.1 cover design and is unchanged in v2.2 |

### Second remediation pass

Three further items were raised on review of the built artifacts and have been implemented:

| Item | Change |
| --- | --- |
| Daily timing window | The Lesson Plan schedule moved from 9:00 am-6:00 pm to the house-standard **9:30 am-6:30 pm**. Every row on both days shifted by 30 minutes, the rows remain contiguous with no gaps, the one-hour lunch stays excluded, and each day still totals exactly 480 instructional minutes (the builder's per-day assertion passes). The "Daily Timing" row in the Course Information table was updated to match |
| Slide 25 content grid | "Git Stores Four Kinds of Object" previously laid its four cards on a fixed 3.17in pitch, so the fourth card ran 10.36in-13.26in and its shadow rendered flush to the slide edge. The row is now computed from the standard 0.85in-12.50in content grid: four **2.71in** cards on a 2.98in pitch, with the connector arrows positioned from the same geometry. The row now ends exactly at 12.50in, matching the equivalent four-card rows elsewhere in the deck |
| Learner Guide lab visuals | Each of the 14 "Lab N Workflow and Acceptance" deck slides was rendered at 150 dpi and cropped to its flow band, producing `courseware/assets/lab-workflows/lab-NN-workflow.png`. `build_learner_guide.py` now inserts the matching diagram into every lab section under a "Lab Workflow" heading - after the objective/scenario/deliverable/tools intro and before "Before You Start" - centred at 6.3in with an italic numbered figure caption naming the flow steps. The Markdown mirror carries the same 14 images and captions. The Learner Guide grew from 69 to 75 pages and the page-numbered TOC was re-injected and re-verified |

This supersedes the earlier position that per-lab visuals were out of scope: the workflow diagrams are generated from the deck itself, so they stay in lockstep with the slides and carry no risk of going stale against GitHub's changing interface (learners still capture their own interface evidence into the Excel Evidence Log).

## Git command cheat sheet placement

| Surface | Form |
| --- | --- |
| Slide deck | "APPENDIX - Git Command Cheat Sheet" section divider plus four quick-reference slides: Setup and Snapshot, Branch/Merge/Rebase, Sync/Remote/Release, Undo and Rescue (slides 136-140), rendered from `C.COMMAND_GROUPS` |
| Learner Guide | "Git Command Reference" chapter with one sub-heading and table per command group, all 56 commands, in both the DOCX/PDF and the Markdown mirror |
| Standalone | `courseware/Git-Command-Cheatsheet.pdf` - two A4 landscape pages, all 56 commands in six grouped columns |

## Lab changes

| Lab | Change |
| --- | --- |
| 03 | Added `git cat-file -p HEAD` object inspection, `commit --amend` with a before/after SHA comparison and the do-not-amend-after-push rule, and a full stash cycle (push / list / pop). Steps 10 -> 14; acceptance criteria 4 -> 5 |
| 04 | Added a rebase-awareness step (what `rebase main` would have produced and why rebasing pulled history is unsafe) and an annotated tag step (`tag -a`, `show`, `push --tags`, draft a release). Steps 9 -> 12; acceptance 4 -> 5 |
| 06 | Added `reset --soft` and `reset --hard` on a throwaway branch, then `git reflog` recovery of the discarded commit via `switch -c rescue <sha>`. Steps 10 -> 13; acceptance 4 -> 5 |
| 08 | Added deliberate GFM practice (headings, emphasis, lists, table, quote, link, image, fenced code block with language, inline code, task list), a slash command, cross-linking with `#<number>` and a commit SHA, @mentions of a user and a team, saved replies, and a global-vs-context search comparison. Steps 9 -> 16; acceptance 4 -> 5 |
| 12 | Added an authentication comparison step set: HTTPS vs SSH remote identification, fine-grained PAT creation, SSH key generation and `remote set-url`, a PAT/SSH/deploy-key comparison, and a 2FA method comparison. Also added CODEOWNERS, `.gitignore` plus `git rm --cached`, Dependabot alert/security-update/version-update distinction, CodeQL setup and trigger detail, and SECURITY.md. Steps 9 -> 17; acceptance 4 -> 5 |

The 14-lab structure, numbering and titles are unchanged. All 14 lab folders and 57 learner-facing files were regenerated.

## Artifact QA

| Check | Result |
| --- | --- |
| PowerPoint | PASS - 150 slides, within the 100-150 two-day band (at the intended ceiling) |
| Slide geometry | PASS - python-pptx sweep of all 150 slides: zero shapes extending past the 7.5in bottom or the 13.333in right edge. Slide 25's four-card row was additionally corrected to end on the 12.50in content grid |
| Slide visual QA | PASS - 83 new and changed slides rendered via soffice -> pdftoppm and reviewed as contact sheets plus targeted full-size renders; no overlap, clipping or overflow found. Remediated slides 4, 5, 11 and 148 re-rendered and confirmed after the fix |
| Admin slide rules | PASS - two About the Trainer profile cards (General Trainer template at 4, named trainer at 5); Course Assessment briefing (10) precedes Assessment Flow (11); TRAQOM digital attendance at both the front (3) and the end (149); closing block runs Final Course Assessment (147) -> Assessment Flow (148) -> Digital Attendance (149) -> Thank You (150) |
| New native-shape diagrams | PASS - three-trees/reset diagram and merge-vs-rebase graph diagram render correctly with real shapes and connectors; detached-HEAD and object-model diagrams likewise |
| Content coverage sweep | PASS - automated term check confirms blob/tree/commit, SHA-1, reflog, cherry-pick, stash, rebase, detached HEAD, blame, `rm --cached`, reset variants, revert, annotated tags, CodeQL, Dependabot, secret scanning, SCIM, SAML, EMU, passkeys, Markdown, slash commands, autolinks, @mentions, Codespaces, dotfiles, Copilot, iterations, Projects Classic, InnerSource, Sponsors and good-first-issue all appear in the deck |
| Git command cheatsheet | PASS - two A4 landscape pages, 56 commands, six groups; Poppler render and text extraction confirm complete headers, commands, purposes and footers with nothing clipped |
| Learner Guide | PASS - 75-page DOCX/PDF plus Markdown mirror; grouped command reference with all 56 commands, an embedded workflow diagram for each of the 14 labs, and detailed procedures for all 14 labs; 42 page-numbered TOC entries re-verified after the images were added |
| Lesson Plan | PASS - 7-page DOCX/PDF, 9:30 am-6:30 pm daily window, 480 instructional minutes per day, contiguous schedule rows, 7 page-numbered TOC entries, Labs 01-14 mapped to current slide numbers |
| Version control record | PASS - v2.2 row present in both the Learner Guide and Lesson Plan with the agreed summary text |
| Cover version | PASS - deck cover shows "Version v2.2 · 18 August 2026", matching the -v2.2 filename; single version number only |
| Lab package | PASS - 14 lab folders and 57 learner-facing files regenerated |
| Excel evidence | PASS - 28 workbooks, 280 formulas, zero formula errors |
| Assessment | UNCHANGED - deliberately frozen at v2.1 per the release scope; `build_assessment.py` is commented out of the orchestrator for this release |
| End-to-end build | PASS - `build_courseware.sh` completes cleanly: PPT + PDF, LP DOCX + PDF, LG MD + DOCX + PDF with injected page-numbered TOCs, plus labs and cheatsheet |

## Lab sequence

1. Install Git, Git Bash and GitHub Desktop
2. Create and Clone a Training Repository
3. Practice Status, Diff, Add, Commit and Log
4. Create Branches and Merge Changes
5. Synchronise with Fetch, Pull and Push
6. Resolve a Merge Conflict and Recover Safely
7. Open a Pull Request and Complete Code Review
8. Coordinate Work with Issues, Discussions and Pages
9. Build and Diagnose a GitHub Actions Check
10. Compare Codespaces, github.dev and Copilot
11. Plan and Track a Release with GitHub Projects
12. Secure and Administer a Repository
13. Contribute through a Fork and Explore the Community
14. Build a GH-900 Readiness Plan

## Superseded artifacts removed

- `courseware/Github-Foundations-Certification-Training-v2.1.pptx`
- `courseware/Github-Foundations-Certification-Training-v2.1.pdf`
- `courseware/QA-ALIGNMENT-v2.1.md`

The v2.1 assessment set in `assessment/` is retained untouched.

## Exam-preparation coverage

The closing block retains the current seven-domain blueprint, the US$99 fee note with regional-pricing caveat, the 100-minute duration, official preparation resources, the Tertiary Infotech practice exam, a six-part exam-day checklist and the Lab 14 weighted readiness dashboard.
