# AGENTS.md

Guidance for AI agents working in this repository.

## Project brief

The existing **Cloud Engineering** course is being revamped into a new **Platform Engineering** course. This repo holds the course outlines and related curriculum material for that work.

## Repo layout

* `README.md` - repo readme
* `outline/` - course outlines, one Markdown file per course
  * `platform-engineering.md` - the new Platform Engineering outline (5 modules over 22 weeks, 3 lessons a week with the 3rd a coaching session, a heading, summary and table per week)
  * `cloud-engineering.md` - the current Cloud Engineering outline (3 modules, tables per module; source: "CE Cohort 12" tab of Google Sheet `1l0Kjis-lhFnDtFRzYnCA-qzrCbHY0QnmpTcE60kdnr4`)
* `knowledge/` - decision records as an [Open Knowledge Format](https://github.com/open-knowledge-format/open-knowledge-format) (OKF v0.3) bundle; see "Decisions" below

## Cloud Engineering course structure

* 3 modules, with units numbered `1.x`, `2.x`, `3.x`
* Units are interleaved with `CO` (coaching) sessions, numbered across the whole course

## Outline format

Use a `#` title, then a `## Module N - Name (X weeks)` heading per module.

* **Platform Engineering** splits each module into weeks: a `### Week N` heading per week (weeks numbered continuously 1-22 across the course), a one or two sentence summary of that week's lessons, then a `Unit | Lesson | Summary` table for that week's three lessons. The 3rd lesson of every week is a coaching session (hands-on group work on Git collaboration and the module assignment; the capstone in Module 5), with a numbered unit like any lesson and a title starting `Coaching:` except the capstone review and presentation. Lesson titles must be vendor- and tool-neutral ("Infrastructure as Code", not "Infrastructure as Code with Terraform"); tool names belong in the Summary column.
* **Cloud Engineering** keeps one `Week | Unit | Lesson | Summary` table per module, with weeks restarting at 1 in each module. Coaching sessions use `CO` in the Unit column. Its Summary column is one short sentence per unit from the "Shared with Students" Google Drive folder (`1_i1UjJpbAXIbDtyjQcRlVGv45mnbDmgr`); blank where no material exists.

The Summary column is one short sentence on what the lesson teaches.

```markdown
# Platform Engineering Course Outline

## Module 1 - Name (2 weeks)

### Week 1

One or two sentences summarising the week's lessons.

| Unit | Lesson | Summary |
| ---- | ------ | ------- |
| 1.1 | Title | One short sentence on what the lesson teaches. |
| 1.2 | Title | One short sentence on what the lesson teaches. |
| 1.3 | Title | One short sentence on what the lesson teaches. |
```

## Conventions

* All changes go through a pull request, assigned to Justin (`jsstrn`) for review. Don't push to `main`.
* Keep files concise and in Markdown.
* When you make a decision, record it in `knowledge/decisions/` in the same PR (see below).

## Decisions

Course decisions are ADR-style records in `knowledge/decisions/`, following OKF v0.3. They replace the old `MEMORY.md` log.

**Reading.** At the start of a session read `knowledge/decisions/index.md`, then `course/index.md`, then the `index.md` of the module you are working on (`module-01` to `module-05`). Each index lists one decision per line with a one-sentence description. Open a decision file only when you need its detail. Ignore entries under "Superseded" unless you need the history.

**Where a decision goes.** If it affects more than one module, it goes in `course/`; otherwise in that module's folder.

**Writing a decision.** One file per decision, with a short lowercase hyphenated name and no number (`merge-vpc-and-compute.md`). `index.md` and `log.md` are reserved names. Start the file with this frontmatter, then `# Context`, `# Decision` and `# Consequences` sections:

```markdown
---
type: Decision
title: "Merge VPC and compute"
description: "VPC networking and EC2 compute are one lesson (1.5)."
status: stable
tags: [aws, networking]
sources:
  - { id: pr-16, resource: https://github.com/ntu-sctp-engineering/course/pull/16 }
generated: { by: "agent:claude-code", at: "2026-12-03" }
verified: { by: "human:jsstrn", at: "2026-12-03" }
---
```

* `generated.by` names the agent that wrote the record; `generated.at` is the date of the decision or of the last meaningful change to the record.
* Add `verified` only when Jesstern (`jsstrn`) made or explicitly approved the decision. Its `at` must not be earlier than `generated.at`. If you rewrite a verified record, remove `verified` until it is confirmed again.
* To replace a decision, keep the old file, set `status: deprecated` and `superseded_by: <new-file>.md`, and move its index entry under "# Superseded".
* Add the new entry to the folder's `index.md` (`* [Title](file.md) - description`, matching the frontmatter), and add a one-line entry to `knowledge/log.md` under today's `## YYYY-MM-DD` heading, newest date first. Only the root `knowledge/index.md` has frontmatter; `log.md` exists only at `knowledge/` root.
