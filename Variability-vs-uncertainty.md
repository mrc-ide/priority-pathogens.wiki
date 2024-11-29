During the Ebola review, we identified potentially a significant issue with the way we were extracting delay distributions. The issue uncovered is that the measure of uncertainty is not sufficiently well characterised, in particular, is the extracted value referring to the variability of the underlying sample (for example the standard deviation of the number of days of observed incubation period) or the uncertainty of the parameter estimate (for example the standard deviation of the estimator itself such as the standard deviation of the posterior means of the incubation period).

During the extraction, we ‘overloaded’ the Parameter uncertainty section of the extraction form and mixed both above types of uncertainty. As part of the Ebola analysis, this has caused several challenges and highlighted that we do need to address this problem properly. The good news is that this has not impacted the Marburg paper and very minor impact on the ongoing Lassa work (which has already been taken care of).

To fix this issue, we are going to have an intermediate fix for the SARS-CoV-1 extraction as they are already ongoing, and we are limited in terms of changes we can implement as we do not want to re-extract all the papers we have completed so far (36% complete currently).


## _Temporary fix for SARS-CoV-1 extraction_

* We have added more options for both the Parameter uncertainty – single type and Parameter uncertainty – paired type by adding options to explicitly state if the measure which is being extracted refers to the sample or the estimator, see screen shots below.
* If you have a paper that reports both measures of uncertainty for the sample and estimator, please capture the measure which refer to the sample and notify the SARS leads (Christian & Thom) of the paper.

 
![image](https://github.com/mrc-ide/priority-pathogens/assets/26151931/d11a849f-658d-40fe-9e66-18f1bf854938)
![image](https://github.com/mrc-ide/priority-pathogens/assets/26151931/b794ff04-0464-449b-bb9f-d88087daad60)

## _Longer-term fix_

* A proposal for the longer-term fix will be discussed during the weekly meeting on Feb 25th (9:30 am GMT)
* Once a solution has been finalised we will post instructions here. This will only impact pathogens post SARS-CoV-1.
 
If you have any questions please reach out to the current pathogen leads.