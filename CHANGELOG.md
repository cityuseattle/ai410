# Changelog

Changes to the AI 410 student site that affect what students do, submit, or how it is graded. One entry per version, a few lines each. Layout and wording fixes are left out: `git log` has every change.

- The site publishes from `main`, so **Unreleased** is already live. It just hasn't been frozen as a version yet.
- Before a major change, freeze the current site with `tools/archive_version.py`. The frozen copies are in [`archive/`](archive/index.html).
- **v3.0 will be the first delivered version.** From then on, any change made during a term also needs a dated note on the site that students can see.

## Unreleased

**Grading follows the v3 syllabus** (Nov 20–25):
- Knowledge Checks are no longer pass/fail. Each quiz is worth 10 points, with unlimited attempts, and the best attempt counts.
- AIC build criteria are worth 12 points each. Part B is scored Application 4, Analysis 8, Evaluation 12 and Design 16, replacing Design 20 / Justify 20. Each Part B challenge page says it is 4% of the final grade.
- Concept Debates are graded Participation 60% / Writing 40%.
- Term Project: the team deliverables add up to 200 points (v0.3 10, proposal 10, v0.7 30, progress report 30, v1.0 40, final report 50, presentation 20, demo 10). The individual "Term Project interview" adds another 200, for 400 in all.
- AIC invite links use the Classroom50 slugs `aic01`–`aic04`.

**Other changes:**
- Post Mortem: students are told it gets answered and that it counts. The lessons then point to the module feedback survey.
- Module 1 has lecture videos and an audio overview.
- Lessons: the Week 1 / Week 2 tabs are searchable, the menu shows which week is open, and the Week N labels are links.
- Concept Debates are explicitly on the Brightspace discussion board. Each Term Project phase is submitted in Brightspace.
- New Term Project System map (`module-5/system-map.html`): the example project drawn as one system, with runs to step through and keyboard shortcuts.
- Novice track, preview on AIC 1 only (ungraded): predict first (`PREDICT.md` committed before prompting), a three-question readiness check before Evaluate, a confidence line in the Evaluate note, and a Guided / Coached / Independent strip showing how Evaluate support fades across modules.

## v2.1: the AI Challenge (Nov 19, 2026)

- The HOS is renamed the **AI Challenge (AIC)** everywhere students can see it. URLs, ids and repo names keep "hos", so Brightspace links and invites still work.
- Modules 1–4: a **Post Mortem** after each challenge (three prompts, no AI, graded under Understand).
- Knowledge Checks: pass/fail at 80%, with unlimited attempts. (Changed again in Unreleased.)
- The Term Project adds a required one-on-one faculty interview in Week 9 or 10.

## v2.0: the grading revamp (Nov 17, 2026) · [frozen copy](archive/v2.0/index.html)

- **Muddiest Point removed.**
- Each HOS has two parts, one per week: Part A: Build and Part B: Apply.
  - The Application Challenge becomes the Part B challenge: 40 of the 100 HOS points, in the repo's `challenge/` folder, with no separate invite.
  - Build criteria: Create 10, Evaluate 15, Analyze 15, Apply 10, Understand 10.
- A Concept Debate and a Knowledge Check every week:
  - each module adds a Debate B;
  - the KC covers theory in week 1 and skills in week 2;
  - Module 5 adds CD09/CD10 and KC09/KC10.
- The Term Project is 40% of the grade, with its points doubled.

## v1.1: content refresh (Nov 16, 2026) · [frozen copy](archive/v1.1/index.html) · tag `v1.1`

Wording and guidance only. The syllabus, rubrics, weights, due dates and how work is submitted are unchanged.

- Three ungraded questions on the course home, before Module 1, about what AI means in this course.
- Each activity is tagged with its AI rule, with a legend explaining the tags.
- Create / Scaffold adds an ungraded "plan before you prompt" step.
- Evaluate explains why it counts and suggests a line for saying which tests and findings were your own.
- HOS guides present the common snags as expected, with "What it teaches" on the snags that show a concept.

## v1.0: first version of the site (Oct 22 to Nov 14, 2026) · tag `v1.0`

- Lessons, HOS guides, simulators and reference pages, published from this repo.
- Team Project renamed **Term Project**. It can be done solo or in a group of up to three (four with instructor approval). Phase 2 (System v0.7) is due at the end of Week 7.
- HOS are submitted by pushing to the Classroom50 repo, not by uploading to Brightspace (Nov 3).
- The AI Use Guide (`start-here/ai-use.html`) gives the AI rule for each activity (Oct 31).
- Added the interactive example Term Project (Flashcard Coach), simulator tours, and anatomy figures in the Module 1–4 lectures.
