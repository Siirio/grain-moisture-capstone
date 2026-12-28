# Grain Moisture Forecast System: Capstone

Capstone Project (CP 2026), Astana IT University.

The system forecasts the moisture of ripe wheat in a specific field for the next 7 to 10 days, from the farmer's moisture meter reading and the weather forecast, so the farmer can choose the day to harvest.

The topic is the team's graduation project. Work that existed before this course is recorded in the [prior-work snapshot](docs/PRIOR_WORK.md) and is not presented as capstone work.

## Assignment 1 evidence

| Deliverable | Document |
| --- | --- |
| Project Charter | [docs/CHARTER.md](docs/CHARTER.md) |
| Agreed MVP | [docs/MVP.md](docs/MVP.md) |
| Prior-work snapshot | [docs/PRIOR_WORK.md](docs/PRIOR_WORK.md) |
| Individual responsibilities | [docs/RACI.md](docs/RACI.md) |
| Repository and task board | this file, [Issues](https://github.com/Siirio/grain-moisture-capstone/issues) |

## Assignment 2 evidence

| Deliverable | Document |
| --- | --- |
| Literature review, comparison matrix, baseline and technology stack, references | [docs/LITERATURE_AND_STACK.md](docs/LITERATURE_AND_STACK.md) |
| Report as submitted | [docs/Assignment2_Literature_Review_and_Stack_Justification_Mirzanov.docx](docs/Assignment2_Literature_Review_and_Stack_Justification_Mirzanov.docx) |

## Team

| Member | Group | GitHub |
| --- | --- | --- |
| Mirzanov Temirlan | SE-2418 | `Siirio` |
| Nurlybek Nurzhan | SE-2430 | `Nurlybek-Nurzhan` |
| Amangeldi Alisher | SE-2428 | `Xurmayo` |

This repository is Mirzanov Temirlan's capstone submission. The other two members share the graduation project.

## Layout

```text
docs/        charter, MVP, prior work, responsibilities, AI log
.github/     pull request template
```

Code and test folders are added when the first MVP task starts.

## Workflow

1. Every task is a GitHub Issue with an owner and acceptance criteria.
2. One task, one branch: `<type>/<issue>-short-name`, where type is `docs`, `feature`, `fix` or `chore`.
3. Commit messages name the issue, for example `docs: add charter (#1)`.
4. Changes reach `main` through a pull request that fills in the template and lists the issues it closes.
5. Another team member approves the pull request. A merge without approval is recorded in the pull request with the reason.
6. Merge with a merge commit, so the history stays complete.

The only direct commit to `main` is the initial repository setup.

## Task board

Columns: `Charter & Setup`, `To Do (MVP)`, `In Progress`, `Review / QA`, `Done`.

Work-in-progress limit: at most 2 issues in `In Progress` per person.

## Checks before a pull request is merged

- [ ] The issue's acceptance criteria are met
- [ ] Links open
- [ ] No secrets and no personal data beyond the team list
- [ ] No invented data, results or sources
- [ ] The author can explain every line
