# Courseware QA and Alignment Report - v2.1

## Release identity

- Course: GitHub Foundations Certification Training
- Course code: TGS-2025053207
- Version: v2.1
- Release date: 15 August 2026
- Duration: 2 days / 16 training hours
- Certification: GitHub Foundations (GH-900)

## Revision objective

Version 2.1 expands the course into a learn-by-doing package. It adds Git and GitHub Desktop installation, the working-tree/staging/local/remote model, command literacy, branch pointers, merge strategies, remote-tracking branches, conflict resolution and safe recovery. Detailed procedures remain in the Learner Guide and individual lab folders; the slides use concept diagrams and concise workflow summaries.

## Source and legacy coverage

The legacy course deck and assessments were reviewed before generation. Useful coverage was retained and reorganised around the January 2026 GH-900 blueprint. The revision also used official Git documentation, GitHub documentation, the supplied `tertiarycourses/githubtutorial` repository, W3Schools Git tutorial, the official Git installer and GitHub Desktop download pages.

The deck follows the seven current exam domains:

1. Understand Git and GitHub basics - 25-30%
2. Work with GitHub repositories - 10-15%
3. Collaborate using GitHub - 10-15%
4. Apply modern development practices - 10-15%
5. Manage projects with GitHub - 5-10%
6. Understand privacy, security and administration - 10-15%
7. Explore the GitHub community - 5-10%

## Artifact QA

| Check | Result |
| --- | --- |
| PowerPoint | PASS - 125 slides, three editable native charts and native shape-based Git process diagrams |
| Strict PPTX validation | PASS - OOXML package validation passed after chart-axis IDs were normalised to schema-valid unsigned values |
| Slide content QA | PASS - required commands include `git status`, `diff`, `add`, `commit`, `log`, `branch`, `switch`, `merge`, `fetch`, `pull`, `push`, `restore` and `revert` |
| Slide procedure boundary | PASS - concise conceptual workflows only; detailed numbered procedures live in the Learner Guide and lab folders |
| Slide visual QA | PASS - full-deck contact-sheet review, targeted full-size renders and fix-and-verify cycle completed |
| Git command cheatsheet | PASS - two-page A4 landscape PDF; Poppler render, OCR and text extraction confirm complete headers, commands and footers |
| Learner Guide | PASS - 61-page DOCX/PDF plus Markdown mirror; command reference and detailed procedures for all 14 labs |
| Procedure numbering | PASS - every lab begins at step 1 in the Word/PDF guide and individual lab README |
| Lesson Plan | PASS - 7-page DOCX/PDF with 480 instructional minutes per day and Labs 01-14 mapped to current slides |
| Lab package | PASS - 14 individual folders and 57 learner-facing files |
| Excel evidence | PASS - 28 workbooks recalculated; 280 formulas and zero formula errors |
| Assessment | PASS - WA has four open-ended K questions; Case Study has six open-ended A questions |
| Assessment verifier | PASS - four v2.1 assessment DOCX files generated; candidate and answer-key PDFs rendered for structural review |
| Public boundary | PASS - assessments, answer keys, references, build tooling, QA renders and `.env` are excluded from GitHub staging |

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

## Assessment coverage

| Criterion | Evidence |
| --- | --- |
| K1 | Written Assessment Question 1; Labs 01-04 |
| K2 | Written Assessment Question 2; Labs 02-06 |
| K3 | Written Assessment Question 3; Labs 07-08 |
| K4 | Written Assessment Question 4; Labs 09-14 |
| A1 | Case Study Question 1; Lab 11 |
| A2 | Case Study Question 2; Lab 09 |
| A3 | Case Study Question 3; Labs 09 and 12 |
| A4 | Case Study Question 4; Lab 09 |
| A5 | Case Study Question 5; Labs 09-12 |
| A6 | Case Study Question 6; Labs 07, 09 and 11 |

## Publication results

- Google Drive identity: PASS - root `10FGZEm0S4ZitsIFLVG3fkZIVuMek6h2R` matched both `.env` records and the supplied link.
- Drive synchronization: PASS - current v2.1 slides, lesson plan and cheatsheet were uploaded; superseded current-folder files were archived; all 57 lab files were checksum-skipped because the Drive copies already matched.
- Assessment permissions: PASS - the candidate WA and Case Study each retain public-reader access; both answer keys have zero `anyone` permissions and anonymous download returns an HTML access/sign-in response rather than either DOCX file.
- LMS-TMS update: PASS - `PUT update-course` returned HTTP 200 for course `TGS-2025053207`; all seven learner-facing URLs were read back and fetched successfully, and protected before/after verification confirmed that non-target fields were unchanged.
- GitHub boundary: PASS - the release scope is limited to learner-facing courseware and labs; assessments, answer keys, references, build tooling, QA renders and `.env` remain excluded. Target: `tertiarycourses/TGS-2025053207-Github-Foundations-Certification-Training`, branch `main`.

## Exam-preparation coverage

The closing block includes the current seven-domain blueprint, US$99 fee note with regional-pricing caveat, 100-minute duration, official preparation resources, the Tertiary Infotech practice exam, a six-part exam-day checklist and the Lab 14 weighted readiness dashboard.
