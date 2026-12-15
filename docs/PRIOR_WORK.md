# Prior-Work Snapshot

**Snapshot date:** 15 December 2026

## Baseline

| Item | Value |
| --- | --- |
| Repository | `Grain-Moisture-Forecast-System/grain-moisture-forecast-system` (private, access on request) |
| Branch | `main` |
| Commit | `643113d84469323669ae1274f155bc3f35c59a01` |
| Commit date | 24 October 2026, 02:16 (UTC+5) |
| Tag | `prob-period-1`, the first submission of graduation project materials |
| This repository | starts at commit `f0c00247b9342f10fc3eeacb5f4c17da6adf4a36` |

Everything at the baseline commit existed before this capstone work and is not counted as capstone work.

## What existed

| Material | Path in the baseline repository |
| --- | --- |
| Project proposal | `docs/project-proposal.md` |
| Evidence of relevance: 4 interviews, survey with 20 responses | `docs/evidence-of-relevance.md` |
| Literature review | `docs/literature-review.md` |
| Existing system comparison | `docs/existing-system-comparison.md` |
| Technology comparison | `docs/research/technology-comparison.md` |
| Requirements and acceptance criteria | `docs/requirements.md` |
| Architecture and diagrams | `docs/architecture/`, `diagrams/` |
| Verification and evaluation plan | `docs/verification-plan.md` |
| Project management and risks | `docs/project-management.md` |
| Clickable prototype with scripted checks, sample data only | `prototype/` |

Selected technologies: React Native with Expo, React with Vite, Java with Spring Boot, PostgreSQL with PostGIS, Python with FastAPI, Docker Compose.

## What did not exist

- No backend, database, model service, real mobile app or real website
- No field measurements and no accuracy result
- No model fitted on data

## Risks at the start

| Risk | Likelihood | Impact | Response |
| --- | --- | --- | --- |
| No field data | High | High | Use published drying data and make no accuracy claim for real fields |
| Harvest happens once a year, so no live season can be tested | High | High | Test on historical weather and past dates |
| Scope too large for the course | High | High | Build the Must items only, in order |
| Contract between Java and Python is late | Medium | High | Do it first (issue #6) |
| Weather source unavailable | Medium | Medium | Store readings and mark the last forecast as outdated |
| A teammate is not available for review or work | Medium | Medium | Backup owners in the [responsibility matrix](RACI.md) |
| Team members are from different groups | Medium | High | Ask the instructor to confirm the team |
