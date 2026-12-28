# Review of Literature, Existing Solutions, and Baseline and Technology Stack Justification

**Project:** Grain Moisture Forecast System  
**Course:** Capstone Project (CP 2026), Astana IT University  
**Student:** Mirzanov Temirlan, SE-2418 (team: Nurlybek Nurzhan, SE-2430; Amangeldi Alisher, SE-2428)  
**Supervisor:** Senior Lecturer Nursultan Khaimuldin  
**Date:** 28 December 2026

# Part A. Review of literature and existing solutions

## A.1 Problem framing

**Core problem.** After ripening, the moisture of wheat standing in the field changes with the weather. A farmer has a handheld meter reading for today and a general weather forecast, but no estimate of the moisture of their own field over the next week [1]. Harvesting above the threshold means drying costs; waiting adds the risk of rain and lower quality [1].

**Users.** Grain farmers in Kazakhstan who choose the harvest day; agronomists and farm managers who order fields for harvest [1].

**Domain constraints.**

| ID | Constraint | Source |
| --- | --- | --- |
| C1 | Ripe wheat; threshold 14% moisture, configurable (13 to 14% is the guide value for safe storage [31]) | [1], [31] |
| C2 | Forecast for 7 to 10 days with a lower and an upper value for each day | [1] |
| C3 | No paired field readings from Kazakhstan exist yet, so no accuracy can be claimed for a real field | [1], [3] |
| C4 | A reading must be stored even when the weather source fails | [1] |
| C5 | Three students; only the MVP Must items are built within the course | [2] |

**Primary evaluation metrics** [3].

| Metric | Definition | Horizons |
| --- | --- | --- |
| MAE | Mean absolute error, percentage points of moisture (wet basis) | 1, 3, 5, 10 days |
| Skill | 1 - MAE(model) / MAE(baseline B0) | 1, 3, 5, 10 days |
| Day error | Forecast minus observed first day at or below the threshold, in days | Pairs that cross the threshold |
| Coverage | Share of observed values inside the forecast range, compared with its nominal level | 1, 3, 5, 10 days |

## A.2 Sources and solutions

Five items were selected: two peer-reviewed forecasting methods, one wheat field-drying thesis, one commercial platform and one state service.

### S1. Dry-down algorithms and the Iowa State Corn DryDown Calculator [4], [5]

**What it achieves.** Martinez-Feria et al. predicted how maize and soybean grain dries in the field, on 102 maize and 36 soybean genotype-by-environment cases from Iowa, Minnesota and North Dakota, with moisture RMSE of 1.8% for maize and 6.7% for soybean [4]. The Iowa State calculator puts such a method in a web tool: the user picks a location, enters one moisture reading and its date, and receives a projection for the next 5 and 10 days [5].

**How it works.** Grain moisture moves from a measured starting value toward the equilibrium moisture of the air (Henderson-Perry and Page forms); the equilibrium moisture is calculated from relative humidity and daily mean temperature [4].

**Where it falls short for this project.** The models are fitted for maize and soybean in the US Midwest and the calculator covers only corn [4], [5], so the coefficients cannot be reused for wheat in Kazakhstan. The model has no rewetting term for rain or dew and needs a measured starting moisture; the authors also note that estimating humidity from temperature may not work in arid places [4]. The tool page shows no rule that combines moisture with forecast rain [5].

### S2. Satellite and weather regression for rice (Brinkhoff et al.) [6]

**What it achieves.** It forecasts field rice moisture 0 to 28 days ahead with an RMSE of 1.6 to 2.6% and predicts the date of the 22% harvest moisture with an RMSE of 6.6 days [6].

**How it works.** Ridge regression on Sentinel-2 vegetation indices and accumulated temperature, trained on 1,620 samples from 247 sites (2022 to 2024) and tested by leaving one year out; ridge did better than Lasso, random forest and LightGBM [6].

**Where it falls short.** The crop is rice in Australia. The method needs hundreds of labelled field samples, which this project does not have (C3), and its reported horizon errors were obtained with observed weather, not with the forecast a farmer sees [6].

### S3. Field drying of soft winter wheat (Thomas, Purdue thesis) [7]

**What it achieves.** It follows the grain of ten soft winter wheat cultivars (five soft red, five soft white) in Indiana in 2012 and 2013, from about 40% down to about 10% moisture [7]. It is the closest wheat data to the harvest range that the team has found [3].

**How it works.** Moisture is related to growing degree days (GDD) after heading: it fell by 2.1% per 10 GDD in the drought year 2012 and by 1.4% per 10 GDD in the cooler and wetter 2013 [7].

**Where it falls short.** It is a study of grain quality and germination, not a forecast tool. Temperature sums alone leave a 1.5 times difference in drying rate between the two years (our reading of the reported rates), and the wheat is soft winter wheat in Indiana, not spring wheat in northern Kazakhstan [7]. The team expects the values to be digitized from figures or requested from the author [3].

### S4. EOSDA Crop Monitoring (commercial) [8], [9]

**What it achieves.** It builds a growth-stage (BBCH) timeline from the sowing date and shows a recommended harvest date 14 days before the optimal harvest time [8]. Its app uses multispectral satellite imagery [9].

**How it works.** A cloud platform with a crop-stage model and satellite monitoring [8], [9].

**Where it falls short.** The reviewed pages show a date but no grain moisture value and no place to enter a meter reading [8], [9]. Sign-up is free and paid tiers are set by area (Essential up to 1,000 ha, Enterprise over 5,000 ha), without published prices [32]. The method and its error are not published on those pages, so it cannot be reproduced or compared by MAE.

### S5. Kazhydromet AgroData (state service, Kazakhstan) [10], [11]

**What it achieves.** It gives farmers weather forecasts, recommended sowing dates and productive soil moisture reserves free of charge [10]. Kazhydromet also publishes yearly forecasts of maturation dates of spring grain for the country or the grain-growing zone [11].

**How it works.** A web service fed by the national meteorological network [10].

**Where it falls short.** The maturation forecast is national or zonal [11], not for one field, and the reviewed pages show no grain moisture forecast [10], [11].

## A.3 Synthesis and gap

**Recurring patterns.**

1. **A measured start plus a weather-driven rate** is enough to project field drying from one reading (S1), and it is the structure that needs the least local data.
2. **Data-driven accuracy costs labelled samples**: the 1.6 to 2.6% RMSE of S2 rests on 1,620 samples [6]; hybrid process and ML models also need multi-year local data [12].
3. **Weather is the input in every forecasting method reviewed** (S1, S2), so forecast error enters the moisture error.

**Common bottlenecks.**

1. **Crop and region transfer.** S1 is maize, S2 is rice, S3 is winter wheat in Indiana. None supplies coefficients for spring wheat in Kazakhstan.
2. **Granularity.** The local service (S5) advises by zone; the field-level product (S4) gives a date without a moisture value.
3. **Validation.** Random splits overstate accuracy when neighbouring samples are alike [13], and tests on observed weather are more optimistic than real use, so whole seasons have to be held out and archived forecasts used [3], [14].

**Gap addressed.** In the reviewed items we found no field-level moisture forecast for wheat in Kazakhstan that starts from the farmer's own meter reading, shows a range, and applies a harvest rule that also considers rain; the dry-down model closest to ours has no rewetting term [4]. The MVP fills this engineering gap with a physical drying model [2]. The research gap, coefficients and accuracy for spring wheat, stays open until paired field readings exist (C3).

# Part B. Comparison matrix

| Criterion | S1 Dry-down algorithms and ISU calculator [4], [5] | S2 Rice regression [6] | S3 Wheat drying thesis [7] | S4 EOSDA [8], [9] | S5 AgroData [10], [11] |
| --- | --- | --- | --- | --- | --- |
| K1 Approach | Starting reading plus weather-driven drying rate | Ridge regression on Sentinel-2 indices and accumulated temperature | Daily field sampling against weather | Satellite imagery and crop-stage (BBCH) model | National meteorological data and agronomic forecasts |
| K2 Key strength | Needs one reading; working web tool | Error reported across horizons; leave-one-year-out test | Wheat, 40% to 10% moisture, ten cultivars, two years | Field-level advice 14 days ahead | Local, free |
| K3 Limitation or failure mode | No rewetting by rain or dew; maize and soybean coefficients | Needs labelled samples and cloud-free imagery; rice only | Temperature sums only; rate differs 1.5 times between years | No moisture value or user reading on the reviewed pages | Zonal maturation dates; no moisture forecast |
| K4 Performance | RMSE 1.8% maize, 6.7% soybean [4] | RMSE 1.6 to 2.6% for 0 to 28 days; harvest date 6.6 days | 2.1% and 1.4% moisture per 10 GDD; no forecast error | Forecast error not published on the reviewed pages | Forecast error not published on the reviewed pages |
| K5 Forecast horizon | 5 and 10 days [5] | 0 to 28 days | None (observations) | Harvest date 14 days in advance | Seasonal dates |
| K6 Input from the farmer | Location, one reading and date | Field location; model needs training samples | Not applicable | Sowing date | None |
| K7 Cost and licence | Public web tool; article CC BY 4.0 [4] | Article CC BY 4.0; data confidential [6] | University repository thesis | Free sign-up; paid tiers, price not published [32] | Free state service [10] |
| K8 Fit to C1 to C3 | C1 no (maize), C2 up to 10 days without our harvest rule, C3 usable as structure | C1 no (rice), C3 no | C1 partial (winter wheat), C2 no, C3 usable for checking model structure | C1 partial, C2 no moisture range, C3 not testable | C1 partial (spring grain), C2 no, C3 not testable |

**Highest-weight criterion:** K8, and within it C1 with C3. A method that cannot be adapted to wheat without local labelled data cannot be built or checked in this course.

# Part C. Baseline and technology stack

## C.1 Baseline benchmark

**B0, "moisture does not change"** [3]. For a reading m0 taken on day t0, the forecast for every horizon h is:

`m_B0(t0 + h) = m0`, for h = 1 ... 10

**Reproduction protocol** [3].

1. **Data:** pairs of readings of one field with the same meter type, at most 10 days apart. Exclusion rules (for example a reading taken with dew) are written before the run.
2. **Error:** `MAE(h) = (1/n) * sum |m_observed(t0 + h) - m_forecast(t0 + h)|` for h = 1, 3, 5, 10.
3. **Split:** whole seasons or whole farms are held out, never random rows [13].
4. **Weather for the compared models:** archived forecasts available at time t0 [14], so the models see what a farmer would have seen.
5. **Report:** data source and version, method, code commit, metric and conditions for each result.

**Second baseline B1:** `m(t0 + h) = max(m_floor, m0 - r * h)`, where r is one constant daily drying rate fitted on the training seasons and m_floor the lowest moisture seen in them. It shows whether weather adds anything to an average rate [3].

**Minimum threshold.** The physical model M1 is accepted only if Skill against B0 is above zero at the horizons shown as reliable, on held-out seasons [3]. If it is not, the MVP does not claim a forecast advantage: the result is reported, the reliable horizon is shortened to where M1 still wins, and the machine learning correction stays out [2], [3].

**Current state.** No field pairs from Kazakhstan exist, so no B0 value is reported yet. The first runs use published wheat drying data [7] and test model structure only, not accuracy for a real field [3].

## C.2 Technology stack

No latency, memory or cost measurements of this system exist yet. The justifications below rest on project constraints, documented capabilities and official requirements.

| Layer | Chosen | Rejected alternative | Justification and evidence |
| --- | --- | --- | --- |
| Baseline | B0 persistence, with B1 constant rate | A trained ML model as the baseline | B0 needs one reading and no fitted parameter. A trained model needs labelled pairs, and there are none (C3) [3] |
| Backend language and framework | Java 21, Spring Boot (Apache 2.0) | Python FastAPI as the only backend | Spring Boot 4.2.0 supports Java 17 to 27, so Java 21 is inside the range [15]; scheduling is built in [16]. A single Python backend would remove one service but contradicts the team's approved split between application data and research code [17] |
| Model service and processing engine | Python, FastAPI, SciPy for numerical integration | Model written in Java with Hipparchus | Drying equations are integrated with `solve_ivp` [18] and coefficients fitted in the same language; FastAPI validates requests and publishes an OpenAPI description [19]. Hipparchus also solves ODEs [20], but every change of the research model would then have to be ported |
| Service integration | REST with JSON, versioned `/forecast` contract | gRPC with Protocol Buffers | One request and one response of at most 10 days need no streaming; JSON is readable in tests, while gRPC adds schema compilation on both sides [17], [21] |
| Data storage | PostgreSQL with PostGIS | MongoDB | Users, fields, readings and forecasts are linked records that need foreign keys [22]; PostGIS stores field points or boundaries in the same database [23]. MongoDB supports geospatial queries [24], but ownership between documents has to be designed in the application [17] |
| Weather source | Open-Meteo forecast and Historical Forecast API | Kazhydromet data | Open-Meteo gives up to 16 days of forecast and archived forecasts for testing (GFS from March 2021) [14]; its free tier allows fewer than 10,000 calls a day and 300,000 a month, for non-commercial use, with CC BY 4.0 attribution [25]. No public API of Kazhydromet for this use was found on the reviewed pages [10] |
| Web client | React with Vite (both MIT) | Next.js | The page calls only the Java API, so server rendering would add a second server [17], [26], [27], [33] |
| Deployment | One host with Docker Compose | Kubernetes | Compose supports single-server production [28]. Kubernetes set up with kubeadm requires 2 GB of RAM on every machine and at least 2 CPUs on a control-plane machine before the application runs [29], and the MVP has no load that needs a cluster [2] |

**Licence cost.** PostgreSQL [30] and Spring Boot [15] use permissive open-source licences and PostGIS uses GPL version 2 or later [23], so these parts have no licence fee. Hosting is not budgeted or chosen yet [17].

**Known cost of the choice.** Two backend languages mean two builds and a network call that can fail. The limit is one internal contract, stored readings before the model is called, and an "outdated" state for the last forecast [1], [17].

# Part D. References (IEEE)

[1] Grain Moisture Forecast System team, "Project Charter," capstone repository, 2026. [Online]. Available: https://github.com/Siirio/grain-moisture-capstone/blob/main/docs/CHARTER.md

[2] Grain Moisture Forecast System team, "Agreed MVP," capstone repository, 2026. [Online]. Available: https://github.com/Siirio/grain-moisture-capstone/blob/main/docs/MVP.md

[3] Grain Moisture Forecast System team, "Verification and Evaluation Plan," graduation project repository (private), commit 643113d, 2026.

[4] R. A. Martinez-Feria, M. A. Licht, R. A. Ordóñez, J. L. Hatfield, J. A. Coulter, and S. V. Archontoulis, "Evaluating maize and soybean grain dry-down in the field with predictive algorithms and genotype-by-environment analysis," Sci. Rep., vol. 9, art. 7167, 2019, doi: 10.1038/s41598-019-43653-1.

[5] Iowa State University Extension and Outreach, "The Corn DryDown Calculator: a tool to guide harvest timing." [Online]. Available: https://crops.extension.iastate.edu/post/corn-drydown-calculator-tool-guide-harvest-timing

[6] J. Brinkhoff, B. W. Dunn, T. Dunn, A. Schultz, and J. Hart, "Forecasting field rice grain moisture content using Sentinel-2 and weather data," Precis. Agric., vol. 26, art. 28, 2025, doi: 10.1007/s11119-025-10228-2.

[7] K. L. Thomas, "Effects of wheat grain moisture: Quality, germination, and relationship to accumulated growing degree days," M.S. thesis, Purdue Univ., West Lafayette, IN, USA, 2014. [Online]. Available: https://docs.lib.purdue.edu/open_access_theses/271

[8] EOS Data Analytics, "EOSDA Crop Monitoring: key functions." [Online]. Available: https://eos.com/products/crop-monitoring/key-functions/

[9] Apple App Store, "EOSDA Crop Monitoring." [Online]. Available: https://apps.apple.com/app/id1474361532

[10] RSE Kazhydromet, "Specialized online application for farmers agrodata.kz launched," Oct. 2020. [Online]. Available: https://kazhydromet.kz/en/post/381

[11] RSE Kazhydromet, "Agrometeorological forecasts." [Online]. Available: https://kazhydromet.kz/en/agrometeorology/agrometeorologicheskie-prognozy

[12] Z. Li, Z. Nie, and G. Li, "Integrating crop modeling and machine learning for the improved prediction of dryland wheat yield," Agronomy, vol. 14, no. 4, art. 777, 2024, doi: 10.3390/agronomy14040777.

[13] T. Kattenborn et al., "Spatially autocorrelated training and validation samples inflate performance assessment of convolutional neural networks," ISPRS Open J. Photogramm. Remote Sens., vol. 5, art. 100018, 2022, doi: 10.1016/j.ophoto.2022.100018.

[14] Open-Meteo, "Historical Forecast API." [Online]. Available: https://open-meteo.com/en/docs/historical-forecast-api

[15] Broadcom, "Spring Boot: System requirements." [Online]. Available: https://docs.spring.io/spring-boot/system-requirements.html

[16] Broadcom, "Spring Framework: Task execution and scheduling." [Online]. Available: https://docs.spring.io/spring-framework/reference/integration/scheduling.html

[17] Grain Moisture Forecast System team, "GMF System Technology Comparison," graduation project repository (private), commit 643113d, 2026.

[18] SciPy, "scipy.integrate.solve_ivp." [Online]. Available: https://docs.scipy.org/doc/scipy/reference/generated/scipy.integrate.solve_ivp.html

[19] FastAPI, "Features." [Online]. Available: https://fastapi.tiangolo.com/features/

[20] Hipparchus, "About Hipparchus." [Online]. Available: https://www.hipparchus.org/

[21] gRPC, "Introduction to gRPC." [Online]. Available: https://grpc.io/docs/what-is-grpc/introduction/

[22] PostgreSQL Global Development Group, "Constraints." [Online]. Available: https://www.postgresql.org/docs/current/ddl-constraints.html

[23] PostGIS Project, "PostGIS." [Online]. Available: https://postgis.net/

[24] MongoDB, "Geospatial queries." [Online]. Available: https://www.mongodb.com/docs/manual/geospatial-queries/

[25] Open-Meteo, "Pricing and terms." [Online]. Available: https://open-meteo.com/en/pricing

[26] Vite, "Getting started." [Online]. Available: https://vite.dev/guide/

[27] Next.js, "Documentation." [Online]. Available: https://nextjs.org/docs

[28] Docker, "Use Compose in production." [Online]. Available: https://docs.docker.com/compose/how-tos/production/

[29] Kubernetes, "Installing kubeadm." [Online]. Available: https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/

[30] PostgreSQL Global Development Group, "License." [Online]. Available: https://www.postgresql.org/about/licence/

[31] W. Wilcke and K. J. Hellevang, "Drying wheat and barley," Univ. of Minnesota Extension. [Online]. Available: https://extension.umn.edu/agriculture/crop-production/small-grains/drying-wheat-and-barley

[32] EOS Data Analytics, "Account and pricing." [Online]. Available: https://eos.com/user-guide/crop-monitoring/account-and-pricing/

[33] Meta, "React," source repository and licence. [Online]. Available: https://github.com/facebook/react

[34] Grain Moisture Forecast System team, "Existing System Comparison," graduation project repository (private), commit 643113d, 2026.

[35] J. S. Sangha et al., "A pin-based probe for electronic moisture meters to determine moisture content in a single wheat kernel," Plant Methods, vol. 20, art. 89, 2024, doi: 10.1186/s13007-024-01194-3.

Web pages were accessed in October to December 2026.

# Appendix. Control questions

**Q1. Why these five sources?** Each answers a different design question: S1 the structure "one reading plus weather", S2 what a data-driven method needs and achieves, S3 whether wheat drying data exist near the harvest range, S4 what a commercial product already gives, S5 what a farmer in Kazakhstan gets free today. OneSoil was reviewed by the team earlier but documents no harvest timing or grain moisture function [34]; the pin-probe study of Sangha et al. measures single kernels and does not forecast [35].

**Q2. Which limitation most motivates the approach, and which metric proves it is overcome?** No reviewed item gives a field-level moisture forecast for wheat in Kazakhstan from the farmer's reading. MAE and Skill against B0 at 1, 3, 5 and 10 days on held-out seasons would show it; day error shows whether the harvest day is usable. Until field pairs exist, only the software path can be shown, not accuracy.

**Q3. Which matrix criterion weighs most?** K8, fit to C1 and C3: without wheat applicability and without a need for local labels, nothing else can be used in this course.

**Q4. How does the baseline show that a more complex solution is needed, and what if the model does not beat it?** B0 is what a farmer implicitly assumes by acting on today's reading. If M1 has Skill of zero or less, the added complexity is not justified at that horizon: it is reported, the reliable horizon is shortened, and ML is not added.

**Q5. Which component is the highest risk, and what is the fallback?** The weather source: an external service whose free tier is for non-commercial use [25]. If it fails, readings are stored and the last forecast is marked outdated [1]. The model service takes weather through one adapter, so another provider or a paid Open-Meteo plan can replace it without changing the backend.

**Q6. Which attractive technology did the constraints rule out?** The satellite and regression approach of S2 reports errors for horizons up to 28 days, longer than any other reviewed item, but needs hundreds of labelled samples that do not exist (C3). Kubernetes was ruled out by the single-host scope and the team size (C5).

**Q7. Which claim rests on evidence rather than assumption?** The kubeadm minimum of 2 GB of RAM per machine and 2 CPUs for a control-plane machine comes from the official installation page [29]; the 1.6 to 2.6% RMSE and the 1,620 samples come from the article of Brinkhoff et al. [6].

# Prior work

The literature search, the comparison of existing systems, the technology comparison and the evaluation plan were first made in the graduation project before this course [3], [17]. New in this assignment: the selection of five items, the matrix on criteria K1 to K8, the reproducible form of the baselines and the stack table for the capstone MVP.
