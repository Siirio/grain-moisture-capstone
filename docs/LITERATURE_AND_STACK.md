# Review of Literature, Existing Solutions, and Baseline and Technology Stack Justification

Project: Grain Moisture Forecast System  
Course: Capstone Project (CP 2026), Astana IT University  
Student: Mirzanov Temirlan, SE-2418  
Team: Nurlybek Nurzhan (SE-2430), Amangeldi Alisher (SE-2428)  
Supervisor: Senior Lecturer Nursultan Khaimuldin  
Date: 28 December 2026

## 1. Problem

Ripe wheat keeps gaining and losing moisture while it stands in the field, depending on the weather. To decide when to harvest, a farmer usually has a reading from a handheld meter for today and a general weather forecast. Neither of them says what the moisture in this particular field will be in a week [1]. If the grain is cut too wet, the farmer pays for drying. If the farmer waits, rain may come and the quality may drop [1].

Our users are grain farmers in Kazakhstan, and also agronomists and farm managers who decide in what order the fields are harvested [1].

The project works within several limits. We forecast only ripe wheat, with a harvest threshold of 14% moisture that can be changed in the settings [1]; extension guidance gives 13 to 14% for safe storage [2]. The forecast has to cover 7 to 10 days and show a lower and an upper value for each day, and a reading must be saved even if the weather service is down [1]. We have no paired field readings from Kazakhstan yet, so we cannot claim any accuracy for a real field [1], [3]. Finally, the team is three students, and during the course we build only the features that the MVP marks as Must [4].

We judge the forecast mainly by the mean absolute error (MAE), in percentage points of moisture on a wet basis, at 1, 3, 5 and 10 days [3]. To see whether the model is worth using, we compare its MAE with that of a simple baseline: skill = 1 - MAE(model) / MAE(baseline). Two further measures are the error, in days, of the predicted first day at or below the threshold, and the share of observed values that fall inside the forecast range [3].

## 2. Related work and existing solutions

We chose five items: two published forecasting methods, one thesis with wheat drying data, one commercial platform and one public service in Kazakhstan.

### 2.1 Dry-down models and the Iowa State calculator

Martinez-Feria et al. modelled how maize and soybean grain dries in the field, using 102 maize and 36 soybean cases from Iowa, Minnesota and North Dakota [5]. They report a root mean square error (RMSE) of 1.8% grain moisture for maize and 6.7% for soybean. In these models (Henderson-Perry and Page forms) the moisture moves from a measured starting value towards the equilibrium moisture of the air, which is calculated from relative humidity and mean daily temperature [5]. Iowa State University offers a web calculator for corn built on the same idea: the user picks a location, enters one reading with its date and gets a projection for the next 5 and 10 days [6].

For our purpose the main problem is the crop. The coefficients were fitted on maize and soybean in the US Midwest [5], so we cannot use them for wheat in Kazakhstan. The model also has no term for grain getting wet again after rain or dew, and the authors warn that estimating humidity from temperature may fail in arid places [5]. The calculator page does not combine the moisture projection with forecast rain [6].

### 2.2 Satellite-based forecasting for rice

Brinkhoff et al. forecast the moisture of rice in Australian fields 0 to 28 days ahead, with an RMSE of 1.6 to 2.6% [7]. They fit a ridge regression to Sentinel-2 vegetation indices and accumulated temperature, using 1,620 samples from 247 sites collected in 2022 to 2024, and test it by leaving one year out. Ridge regression did better than Lasso, random forest and LightGBM. The date when rice reaches 22% moisture was predicted with an RMSE of 6.6 days [7].

The evaluation is careful, but we cannot repeat the method. It needs a large set of labelled field samples that we do not have, it was built for rice, and its errors were measured with observed weather instead of the forecast a farmer would actually see [7].

### 2.3 Field drying of soft winter wheat

In a master's thesis at Purdue University, Thomas followed ten soft winter wheat cultivars in Indiana in 2012 and 2013, from about 40% down to about 10% moisture [8]. Drying is described through growing degree days (GDD) after heading: moisture fell by 2.1% per 10 GDD in the drought year 2012 and by 1.4% per 10 GDD in the cooler, wetter 2013 [8]. These are the closest wheat data to the harvest range that our team has found [3].

The work studies grain quality and germination and was not meant as a forecasting tool. The two years differ by a factor of about 1.5, which suggests to us that temperature sums alone are not enough. It is also winter wheat from a different climate than northern Kazakhstan [8]. We expect to digitise the values from the figures or ask the author for them [3].

### 2.4 EOSDA Crop Monitoring

EOSDA Crop Monitoring is a commercial platform that builds a timeline of growth stages from the sowing date and shows a recommended harvest date 14 days before the optimal time [9]. Its mobile app works with multispectral satellite images [10]. Sign-up is free, and the paid plans depend on the farm area (Essential up to 1,000 ha, Enterprise over 5,000 ha), but prices are not published [11].

On the pages we read there is no grain moisture value and no way to enter a meter reading [9], [10]. The method and its error are not described there either, so we cannot compare it with our model.

### 2.5 Kazhydromet AgroData

AgroData is a free online service of Kazhydromet, the national hydrometeorological service. It gives weather forecasts, recommended sowing dates and data on productive soil moisture [12]. Kazhydromet also publishes yearly forecasts of when spring grain will mature, for the whole country or for the grain-growing zone [13]. This is local and free, but the maturity dates are not given per field, and we found no forecast of grain moisture [12], [13].

### 2.6 What these have in common, and the gap

A measured starting value plus a drying rate that depends on the weather is enough to project field drying from a single reading, and it needs the least local data (section 2.1). Methods that learn from data can be accurate, but they pay for it in samples: the result for rice rests on 1,620 of them [7], and hybrid crop and machine learning models also need local data over many years [14].

Three difficulties come up repeatedly. Results do not transfer between crops and regions, and none of the sources gives coefficients for spring wheat in Kazakhstan. The advice is either regional (AgroData) or a date without a moisture value (EOSDA). And accuracy is easy to overstate: random splits look better than they should when neighbouring samples are similar [15], and tests with observed weather are more favourable than real use. For this reason we plan to hold out whole seasons and to use archived forecasts [3], [16].

In the sources we reviewed we did not find a moisture forecast for an individual wheat field in Kazakhstan that starts from the farmer's own reading, shows a range and takes rain into account when it suggests a harvest day. Our MVP addresses this engineering gap with a physical drying model [4]. The research question, namely the coefficients and accuracy for spring wheat, remains open until we have paired field readings.

## 3. Comparison matrix

<!--landscape-->

Table 1. Comparison of the reviewed sources and solutions

| Source | Approach | Key strength | Limitations | Performance | Cost and licence | Fit to our project |
| --- | --- | --- | --- | --- | --- | --- |
| Martinez-Feria et al. and Iowa State calculator [5], [6] | Measured reading plus weather-driven drying rate; 5 and 10 day projection | Needs only one reading; working web tool | Maize and soybean coefficients; no rewetting by rain or dew | RMSE 1.8% (maize), 6.7% (soybean) | Public web tool; article under CC BY 4.0 | Structure can be reused; coefficients cannot |
| Brinkhoff et al. [7] | Ridge regression on Sentinel-2 indices and accumulated temperature; 0 to 28 days | Error reported across horizons; leave-one-year-out test | Needs many labelled samples and cloud-free images; rice only | RMSE 1.6 to 2.6%; harvest date RMSE 6.6 days | Article under CC BY 4.0; data confidential | Cannot be built without local samples |
| Thomas [8] | Field sampling; drying related to growing degree days | Wheat, 40% to 10% moisture, ten cultivars, two years | Temperature sums only; winter wheat in Indiana | 2.1% and 1.4% moisture per 10 GDD; no forecast error | University repository | Useful for checking the model structure |
| EOSDA Crop Monitoring [9], [10] | Satellite images and growth stage model | Field-level harvest date 14 days ahead | No moisture value or user reading on the pages reviewed | Error not published | Free sign-up; paid plans without listed prices [11] | Gives no moisture range; cannot be tested by MAE |
| Kazhydromet AgroData [12], [13] | National weather data and agronomic forecasts | Free and local | Maturity dates for large zones; no moisture forecast | Error not published | Free state service | Covers spring grain but not a single field |

<!--portrait-->

For us the most important column is the last one. A method that cannot be adapted to wheat without local labelled data can be neither built nor checked within this course, however good its published numbers are.

## 4. Baseline and technology stack

### 4.1 Baseline

Our baseline, called B0, assumes that moisture does not change [3]. If m0 is the reading taken on day t0, then for every horizon h from 1 to 10 days:

`B0(t0 + h) = m0`

It is evaluated as follows [3]. We take pairs of readings from the same field, made with the same type of meter and at most 10 days apart. Rules for excluding a pair, for example a reading taken on wet grain, are written down before the run. The MAE is computed separately for horizons of 1, 3, 5 and 10 days. Whole seasons or whole farms are held out, never randomly chosen rows [15]. The models that are compared with the baseline receive only the forecasts that were available on day t0 [16]. Every result is recorded with its data source, method, code version, metric and conditions.

A second baseline, B1, lets moisture fall by a constant amount r per day, but not below the lowest value seen in the training data:

`B1(t0 + h) = max(m_floor, m0 - r * h)`

The rate r is fitted on the training seasons. B1 shows whether using the weather adds anything to an average drying rate [3].

The physical model is accepted only if its skill against B0 is above zero on held-out seasons, at the horizons that the application presents as reliable [3]. If it is not, we report that, shorten the reliable horizon to the range where the model still wins, and do not add a machine learning correction [3], [4]. There are no field pairs from Kazakhstan so far, so we do not yet report a value for B0. The first runs will use published wheat drying data [8] and can only check the structure of the model [3].

### 4.2 Technology stack

We have not measured latency, memory use or running cost yet. The choices below are therefore based on the project limits and on official documentation.

Table 2. Baseline and technology stack

| Layer | Chosen | Rejected alternative | Reason |
| --- | --- | --- | --- |
| Baseline | No change (B0), plus constant rate (B1) | A trained machine learning model | B0 has no fitted parameters. A trained model needs labelled pairs, which we do not have [3]. |
| Backend | Java 21 with Spring Boot | Python (FastAPI) as the only backend | Spring Boot 4.2.0 supports Java 17 to 27 [17] and has built-in scheduling [18]. One Python backend would be simpler, but the team agreed to keep application data apart from research code [19]. |
| Model service | Python with FastAPI and SciPy | The model in Java with Hipparchus | SciPy integrates the drying equations [20] and the coefficients are fitted in the same language; FastAPI validates requests and documents the API [21]. Hipparchus can also solve such equations [22], but every change in the research model would have to be ported. |
| Communication | REST with JSON and a versioned `/forecast` contract | gRPC | One request and a response of at most 10 days need no streaming. JSON is easy to read in tests, while gRPC adds a code generation step on both sides [19], [23]. |
| Database | PostgreSQL with PostGIS | MongoDB | Users, fields, readings and forecasts are related records that need foreign keys [24], and PostGIS keeps field locations in the same database [25]. MongoDB supports geographic queries [26], but ownership rules would have to be written in the application [19]. |
| Weather data | Open-Meteo | Kazhydromet | Open-Meteo offers up to 16 days of forecast and an archive of past forecasts (GFS from March 2021) [16]. Non-commercial use is free below 10,000 calls a day and 300,000 a month, with attribution (CC BY 4.0) [27]. We found no public Kazhydromet API [12]. |
| Web client | React with Vite | Next.js | The site only calls the Java API, so server rendering would add a second server [19], [28], [29], [30]. |
| Deployment | One server with Docker Compose | Kubernetes | Docker documents Compose for a single server [31]. Kubernetes installed with kubeadm needs 2 GB of RAM per machine and 2 CPUs for the control plane before our application even starts [32], and our MVP has no load that calls for a cluster [4]. |

None of the main components requires a licence fee: PostgreSQL and Spring Boot have permissive open-source licences [17], [33], and PostGIS is under the GPL [25]. Hosting has not been chosen or budgeted yet [19]. The price of this design is two backend languages, so two builds and a network call that can fail. We limit this with a single internal contract, by saving the reading before the model is called, and by marking the last forecast as outdated when the call fails [1], [19].

## References

[1] Grain Moisture Forecast System team, "Project Charter," capstone repository, 2026. [Online]. Available: https://github.com/Siirio/grain-moisture-capstone/blob/main/docs/CHARTER.md

[2] W. Wilcke and K. J. Hellevang, "Drying wheat and barley," Univ. of Minnesota Extension. [Online]. Available: https://extension.umn.edu/agriculture/crop-production/small-grains/drying-wheat-and-barley

[3] Grain Moisture Forecast System team, "Verification and Evaluation Plan," graduation project repository (private), commit 643113d, 2026.

[4] Grain Moisture Forecast System team, "Agreed MVP," capstone repository, 2026. [Online]. Available: https://github.com/Siirio/grain-moisture-capstone/blob/main/docs/MVP.md

[5] R. A. Martinez-Feria, M. A. Licht, R. A. Ordóñez, J. L. Hatfield, J. A. Coulter, and S. V. Archontoulis, "Evaluating maize and soybean grain dry-down in the field with predictive algorithms and genotype-by-environment analysis," Sci. Rep., vol. 9, art. 7167, 2019, doi: 10.1038/s41598-019-43653-1.

[6] Iowa State University Extension and Outreach, "The Corn DryDown Calculator: a tool to guide harvest timing." [Online]. Available: https://crops.extension.iastate.edu/post/corn-drydown-calculator-tool-guide-harvest-timing

[7] J. Brinkhoff, B. W. Dunn, T. Dunn, A. Schultz, and J. Hart, "Forecasting field rice grain moisture content using Sentinel-2 and weather data," Precis. Agric., vol. 26, art. 28, 2025, doi: 10.1007/s11119-025-10228-2.

[8] K. L. Thomas, "Effects of wheat grain moisture: Quality, germination, and relationship to accumulated growing degree days," M.S. thesis, Purdue Univ., West Lafayette, IN, USA, 2014. [Online]. Available: https://docs.lib.purdue.edu/open_access_theses/271

[9] EOS Data Analytics, "EOSDA Crop Monitoring: key functions." [Online]. Available: https://eos.com/products/crop-monitoring/key-functions/

[10] Apple App Store, "EOSDA Crop Monitoring." [Online]. Available: https://apps.apple.com/app/id1474361532

[11] EOS Data Analytics, "Account and pricing." [Online]. Available: https://eos.com/user-guide/crop-monitoring/account-and-pricing/

[12] RSE Kazhydromet, "Specialized online application for farmers agrodata.kz launched," Oct. 2020. [Online]. Available: https://kazhydromet.kz/en/post/381

[13] RSE Kazhydromet, "Agrometeorological forecasts." [Online]. Available: https://kazhydromet.kz/en/agrometeorology/agrometeorologicheskie-prognozy

[14] Z. Li, Z. Nie, and G. Li, "Integrating crop modeling and machine learning for the improved prediction of dryland wheat yield," Agronomy, vol. 14, no. 4, art. 777, 2024, doi: 10.3390/agronomy14040777.

[15] T. Kattenborn et al., "Spatially autocorrelated training and validation samples inflate performance assessment of convolutional neural networks," ISPRS Open J. Photogramm. Remote Sens., vol. 5, art. 100018, 2022, doi: 10.1016/j.ophoto.2022.100018.

[16] Open-Meteo, "Historical Forecast API." [Online]. Available: https://open-meteo.com/en/docs/historical-forecast-api

[17] Broadcom, "Spring Boot: System requirements." [Online]. Available: https://docs.spring.io/spring-boot/system-requirements.html

[18] Broadcom, "Spring Framework: Task execution and scheduling." [Online]. Available: https://docs.spring.io/spring-framework/reference/integration/scheduling.html

[19] Grain Moisture Forecast System team, "GMF System Technology Comparison," graduation project repository (private), commit 643113d, 2026.

[20] SciPy, "scipy.integrate.solve_ivp." [Online]. Available: https://docs.scipy.org/doc/scipy/reference/generated/scipy.integrate.solve_ivp.html

[21] FastAPI, "Features." [Online]. Available: https://fastapi.tiangolo.com/features/

[22] Hipparchus, "About Hipparchus." [Online]. Available: https://www.hipparchus.org/

[23] gRPC, "Introduction to gRPC." [Online]. Available: https://grpc.io/docs/what-is-grpc/introduction/

[24] PostgreSQL Global Development Group, "Constraints." [Online]. Available: https://www.postgresql.org/docs/current/ddl-constraints.html

[25] PostGIS Project, "PostGIS." [Online]. Available: https://postgis.net/

[26] MongoDB, "Geospatial queries." [Online]. Available: https://www.mongodb.com/docs/manual/geospatial-queries/

[27] Open-Meteo, "Pricing and terms." [Online]. Available: https://open-meteo.com/en/pricing

[28] Vite, "Getting started." [Online]. Available: https://vite.dev/guide/

[29] Next.js, "Documentation." [Online]. Available: https://nextjs.org/docs

[30] Meta, "React," source repository and licence. [Online]. Available: https://github.com/facebook/react

[31] Docker, "Use Compose in production." [Online]. Available: https://docs.docker.com/compose/how-tos/production/

[32] Kubernetes, "Installing kubeadm." [Online]. Available: https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/

[33] PostgreSQL Global Development Group, "License." [Online]. Available: https://www.postgresql.org/about/licence/

[34] Grain Moisture Forecast System team, "Existing System Comparison," graduation project repository (private), commit 643113d, 2026.

[35] J. S. Sangha et al., "A pin-based probe for electronic moisture meters to determine moisture content in a single wheat kernel," Plant Methods, vol. 20, art. 89, 2024, doi: 10.1186/s13007-024-01194-3.

Web pages were accessed between October and December 2026.

## Appendix A. Control questions

**Q1. Why these five sources?** Each one answers a different question we had. The maize and soybean work shows that one reading and the weather can be enough; the rice study shows what a data-driven method needs; the thesis shows whether wheat drying data exist near the harvest range; EOSDA shows what a commercial product offers; AgroData shows what a farmer in Kazakhstan already gets for free. We also looked at OneSoil, but we found no harvest timing or grain moisture function in it [34], and the probe study by Sangha et al. measures single kernels without forecasting [35].

**Q2. Which limitation motivates the approach most, and how will we show that it is solved?** The lack of a moisture forecast for a single wheat field that starts from the farmer's reading. MAE and skill against B0 on held-out seasons would show whether our forecast is useful, and the error in days would show whether the harvest day can be trusted. Without field pairs we can only show that the software works.

**Q3. Which criterion in the matrix matters most?** Fit to the project: the method has to work for wheat and must not require local labelled data that we do not have.

**Q4. What if the model does not beat the baseline?** B0 is in effect what a farmer assumes when acting on today's reading. If our skill is zero or negative at some horizon, the extra complexity is not justified there. We would report it, show a shorter reliable horizon and not add machine learning.

**Q5. What is the biggest risk in the stack?** The weather source, because it is an external service and its free tier is for non-commercial use only [27]. If it is unavailable, readings are still saved and the last forecast is marked as outdated [1]. The model service gets weather through one adapter, so we can switch to another provider or a paid plan without touching the backend.

**Q6. Which attractive option did our constraints rule out?** The satellite regression used for rice covers the longest horizon among the sources, but it needs labelled field samples that we do not have. Kubernetes was rejected because we deploy to one server with a team of three.

**Q7. Which claims rest on documentation or data?** For example, the Kubernetes memory and CPU minimums come from the official installation page [32], and the rice error of 1.6 to 2.6% with 1,620 samples comes from the article by Brinkhoff et al. [7].

## Appendix B. Prior work

The literature search, the comparison of existing systems, the technology comparison and the evaluation plan were first prepared for our graduation project, before this course [3], [19], [34]. For this assignment we selected five items, compared them in Table 1, wrote the baselines in a form that can be reproduced and justified the stack of the capstone MVP.
