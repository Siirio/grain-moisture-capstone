# Project Charter

**Project:** Grain Moisture Forecast System
**Supervisor of the graduation project:** Senior Lecturer Nursultan Khaimuldin

## 1. Problem statement

The moisture of ripe wheat changes with the weather: it falls on warm dry days and rises after rain or heavy dew. Farmers decide when to harvest from a handheld moisture meter reading and a general weather forecast. Neither tells them how the moisture in their own field will change over the next week.

Harvesting too early means drying costs. Waiting too long risks rain, delay and lower quality. Four interviews and a survey with 20 responses, collected before this course, support that the problem matters. They are exploratory evidence, not a representative study.

## 2. Stakeholders

| Stakeholder | Interest | Influence | Engagement |
| --- | --- | --- | --- |
| Farmers | Know which day to harvest, also with a weak connection | High | Interviews, usability check |
| Agronomists and farm managers | Compare fields and plan the harvest order | Medium | Usability check |
| Course instructor | Evidence for the course learning outcomes | High | Assignment submissions and defence |
| Graduation project supervisor | Quality and feasibility of the project | High | Review of deliverables |
| Project team | Deliver the MVP on schedule | High | GitHub Issues and pull requests |

## 3. Objectives

- **Product:** show a farmer the expected moisture of one field for 7 to 10 days, as a range, and the first suitable day to harvest.
- **Engineering:** deliver a thin end-to-end slice: web page, Java backend, database, Python model service.
- **Academic:** plan, build, test and document the work with traceable evidence in this repository.

## 4. Scope

**In scope**

- Ripe wheat, the crop threshold of 14% moisture as a configurable setting
- Fields and moisture readings entered by a user
- A forecast from a physical drying model that uses weather data
- A recommendation: the first forecast day at or below the threshold with no significant rain, or that there is none

**Out of scope**

- Building sensors or moisture meters
- Crops other than wheat
- Yield or price forecasts, sowing advice
- Control of dryers or elevator equipment
- Fields outside Kazakhstan

Items postponed to later versions are listed in the [MVP](MVP.md).

## 5. Success criteria

| ID | Criterion | How it is measured |
| --- | --- | --- |
| S1 | A user adds a field and a reading and sees a forecast of 7 to 10 days with a lower and an upper value for each day | Automated end-to-end test |
| S2 | The recommendation follows the rule in section 4 | Automated tests on constructed forecasts, including a day with rain and a case with no suitable day |
| S3 | The physical model is compared with the baseline "moisture does not change", as mean absolute error at 1, 3, 5 and 10 days | Evaluation report that names the data, method, code version and conditions |
| S4 | If the weather source fails, the reading is still stored and the last forecast is marked as outdated | Automated test with the source switched off |
| S5 | Every change to `main` after the initial setup goes through a pull request that references an issue | Repository history |

**Limit of S3:** there are no field measurements from Kazakhstan yet. Until there are, no accuracy is claimed for a real field.

## 6. Constraints and assumptions

- Work must be done during the course; earlier work is only a baseline.
- Field data depend on agreements with farms that are not in place.
- How farmers decide today is partly an assumption that needs more interviews.
