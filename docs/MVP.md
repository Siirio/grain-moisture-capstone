# Agreed MVP

The capstone MVP is one complete path: add a field, enter a moisture reading, get a forecast and a harvest recommendation. It is smaller than the first version of the graduation project.

## Must have

| ID | Feature | Issue | Definition of Done |
| --- | --- | --- | --- |
| M1 | Versioned contract between backend and model service | [#6](https://github.com/Siirio/grain-moisture-capstone/issues/6) | Request and response are documented and both services pass tests against them |
| M2 | Physical drying model | [#7](https://github.com/Siirio/grain-moisture-capstone/issues/7) | Returns 7 to 10 days with a range and is compared with "moisture does not change" |
| M3 | Backend for fields and readings | [#8](https://github.com/Siirio/grain-moisture-capstone/issues/8) | A field and a reading are saved; a reading outside 0 to 100 is rejected; the forecast is stored |
| M4 | Web page with field, forecast and recommendation | [#9](https://github.com/Siirio/grain-moisture-capstone/issues/9) | A user completes the path; the recommendation is above the chart and is shown in words, not only color |
| M5 | Automated end-to-end checks | [#10](https://github.com/Siirio/grain-moisture-capstone/issues/10) | The path and the failure of the weather source are tested |

## Should have, if the Must items are done

| Feature | Why it is not a Must |
| --- | --- |
| Offline reading entry in a mobile app | Needs a mobile app and synchronization. It is important for real use but not needed to prove the forecast path |
| Rain warnings | Need push delivery, which depends on the mobile app |
| Sign-in with email | The demonstration can use one test account. Sign-in adds an email provider that is not chosen |

## Deferred

| Feature | Reason |
| --- | --- |
| Machine learning correction | It is kept only if it improves accuracy, and there is no data to show that yet |
| Sentinel-2 ripening date and field boundaries | The forecast does not depend on it |
| Other crops | Their coefficients would have to be fitted on data |
| Kazakh and Russian interface | Required for real users, not for proving the forecast path |

## Difference from the graduation project requirements

The graduation project marks offline entry, rain warnings, sign-in and three languages as required for its first version. They are postponed here only for the capstone MVP, to fit the course length. The graduation requirements do not change.
