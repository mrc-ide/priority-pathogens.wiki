During the Ebola review, we identified potentially a significant issue with the way we were extracting delay distributions. The issue uncovered is that the measure of uncertainty is not sufficiently well characterised, in particular, is the extracted value referring to the variability of the underlying sample (for example the standard deviation of the number of days of observed incubation period) or the uncertainty of the parameter estimate (for example the standard deviation of the estimator itself such as the standard deviation of the posterior means of the incubation period).

During the extraction, we ‘overloaded’ the Parameter uncertainty section of the extraction form and mixed both above types of uncertainty. As part of the Ebola analysis, this caused several challenges and highlighted that we do need to address this problem properly. The good news is that this has not impacted the Marburg paper and very minor impact on the Lassa work (which was taken care of).

To fix this issue, we used an intermediate fix for the SARS-CoV-1 extraction as they were already ongoing, and we were limited in terms of changes we can implement as we do not want to re-extract all the papers we have completed so far (36% complete when we uncovered the problem).


## _REDCAP APPROACH FOR NIPAH ONWARDS_

The text below refers to a central estimate and variability, but this also applies to e.g. a shape and scale parameter, shape and rate etc.

When extracting a parameter in Redcap, the top section of the parameter form is where we extract the centrality of the parameter. We extract this as "Parameter value type" (see yellow in image below): if there is a single central estimate (e.g. mean/median), we extract the value in the "parameter value" field (see orange in image below), or if there are multiple central estimates to be aggregated (e.g. range across mean/medians, if rule of 3 applies), we extract these values in the "Parameter range" "lower value" and "upper value" fields (see pink in image below).

<img width="643" alt="image" src="https://github.com/user-attachments/assets/fa923b8c-7b50-4812-8613-282c4269a029">

The UNCERTAINTY section immediately below is where the uncertainty surrounding the central estimate(s) is extracted, e.g. the standard error of the mean or the 95% CI, which would be extracted in the "Single" and "Paired" uncertainty fields respectively (see image below).

<img width="643" alt="image" src="https://github.com/user-attachments/assets/8c10a51c-80c2-4582-a937-bca9486224d2">

However, if we want to capture parameter variability, distinct from the uncertainty surrounding the central estimate, then we progress to the VARIABILITY section immediately below and tick "add paired parameter". We extract this as "Paired parameter - value type single or paired" (see yellow in image below): if there is a single measure of variability (e.g. standard deviation), we extract this value in the "Paired parameter - value" field (see orange in image below), or if variability is reported as an interval (e.g. IQR, range), we extract these values in the "Paired parameter - range" fields (see pink in image below). Furthermore, if there are multiple measures of variability to be aggregated (e.g. range across standard deviations/IQRs, if rule of 3 applies), we extract these values in the "Paired parameter - paired range" "lower value" and "upper value" fields (see purple in image below).

<img width="643" alt="image" src="https://github.com/user-attachments/assets/105d3e7a-cd69-4ca7-afa4-b2ddc0d9bcf3">

Finally, if there is uncertainty surrounding the variability parameter, this is captured in the VARIABILITY UNCERTAINTY section immediately below; e.g. the standard error of the standard deviation or the 95% CI of the standard deviation, which would be extracted in the "Paired parameter uncertainty single" and "Paired parameter uncertainty paired" uncertainty fields respectively (see image below). 

<img width="643" alt="image" src="https://github.com/user-attachments/assets/8955ae7b-f65e-4465-9045-06233dcd56e9">

If a distribution is fitted to the parameter overall, this is extracted in the VARIABILITY DISTRIBUTION section (see image below).

<img width="643" alt="image" src="https://github.com/user-attachments/assets/a23a4346-9fff-42b3-80e1-10553999d40d">


## _Temporary fix for SARS-CoV-1 extraction_

* We added more options for both the Parameter uncertainty – single type and Parameter uncertainty – paired type by adding options to explicitly state if the measure which is being extracted refers to the sample or the estimator, see screen shots below.
* If you have a paper that reports both measures of uncertainty for the sample and estimator, please capture the measure which refer to the sample and notify the SARS leads (Christian & Thom) of the paper.

 
![image](https://github.com/mrc-ide/priority-pathogens/assets/26151931/d11a849f-658d-40fe-9e66-18f1bf854938)
![image](https://github.com/mrc-ide/priority-pathogens/assets/26151931/b794ff04-0464-449b-bb9f-d88087daad60)


## _Longer-term fix for Zika_

* A longer-term solution was implemented for Zika and will be used for the remaining pathogens. This basically doubled up the number of extracted parameters so for a single parameter (say the generation time, GT) you could extract in a single form: 
- under what is labelled "Parameter 1": an estimate for a measure of centrality (e.g. mean GT) + uncertainty in this measure (in the form of a paired interval or a single value, e.g. 95%CI on the mean GT)
- under "Parameter 2": an estimate of population variability (e.g. standard deviation of the GT) + corresponding uncertainty (again, in the form of a paired interval or a single value, e.g. 95%CI on the std of the GT).

* In order to be as generic as possible the two entries above are not labelled as "measure of centrality" and "variability" but rather "parameter 1" and "parameter 2" so that we can also extract information reported in other formats. This could be for example if the GT distribution is parameterised as a Gamma and the shape and scale of the gamma are estimated; then we would extract:
- under "Parameter 1": the shape estimate (central estimate + uncertainty)
- under "Parameter 2": the scale estimate (central estimate + uncertainty)

 
If you have any questions please reach out to the current pathogen leads.