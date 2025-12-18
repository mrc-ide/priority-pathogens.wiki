We are doing the quality assessment on an article basis. This must be completed even if only a model or outbreak is extracted (e.g. no parameters). 

# Model QA

If only model data is extracted from an article, please answer **QA1-QA4**, and **mark QA5-QA7 as not applicable**. If any parameters are also extracted from an article, please consult the relevant parameter section(s).

#### Is the methodological/statistical approach suitable (how the data is used)?

QA1. Clear and reproducible
> Have model equations been provided? Has the code been made available? Without at least one of these, the model is not clear and reproducible. A model diagram alone is not sufficient to satisfy this question.

QA2. Robust and appropriate for the aim [subjective criteria]
> Does the model structure capture the important elements of the epidemiology of the pathogen required to answer the research question posed? Is there stratification by age or other important risk factors? Is the model overly complex? How has the model been fitted – this should be described.

#### Are the assumptions appropriate (input parameters/assumptions – what goes into the methodology)?

QA3. Clear and reproducible
> Have all of the model assumptions been clearly stated, or can they be inferred from the model equations (e.g. homogeneous mixing)? Has the code been made available? Have all of the key parameters been defined? If a Bayesian analysis has been used, the priors should be described.

QA4. Justified (published study or analysis of data) [objective criteria]
> Parameters sources, including ranges for sensitivity analyses, must be clearly stated, ideally with reference to the papers from which they were taken.   

#### Mark QA5-QA7 as not applicable

# Outbreak QA

If only outbreak data is extracted from an article:

#### Are the data appropriate for the selected methodological approach?

QA5. Clearly described and reproducible
> Select 'YES'.

#### Mark QA1-4 and QA6-7 as not applicable.


# Parameter QA

## Genomic

#### Is the methodological/statistical approach suitable (how the data is used)?

QA1. Clear and reproducible

> This means enough information / reference to methodological papers / code to reproduce the analysis. Used software/programs/packages should be named. If it's a Bayesian analysis, priors should be described.

QA2. Robust and appropriate for the aim [subjective criteria]

> Maximum likelihood and Bayesian phylogenetic approaches are more robust than distance-based or parsimonious approaches.

#### Are the assumptions appropriate (input parameters/assumptions – what goes into the methodology)?

QA3. Clear and reproducible
> Are assumptions and parameter values used as inputs clearly stated? Look for: nucleotide substitution model, molecular clock assumptions, and underlying demographic process (e.g. coalescent or birth-death)

QA4. Justified (published study or analysis of data) [objective criteria]
> Each assumption should be justified or referenced. Look for preliminary or sensitivity analyses that help support chosen assumptions. Model selection is ideal, but not required. Assumptions that are overly simplified and outdated: strict molecular clock, constant coalescent, JC or F81 substitution models.

#### Are the data appropriate for the selected methodological approach?
QA5. Clearly described and reproducible

> For example,
> 1.	Is data collection and selection described? How were samples chosen for sequencing? If publicly available/previously published data used, where were these obtained and how were sequences selected (inclusion/exclusion criteria, sampling)
> 2.	Is the breadth of included sequences appropriate for the research question? Are there enough sequences to answer the question? The analysis might include broader selection of sequences than you might expect.

#### Are issues in data

QA6. Clearly discussed and acknowledged
> e.g. a sentence in the discussion stating how selection of chosen sequences might effect results.

QA7. Accounted for in chosen methodological approach
> e.g. did they quality check the publicly available data?



## Growth rate - TBD

#### Is the methodological/statistical approach suitable (how the data is used)?

QA1. Clear and reproducible

QA2. Robust and appropriate for the aim [subjective criteria]

#### Are the assumptions appropriate (input parameters/assumptions – what goes into the methodology)? 

QA3. Clear and reproducible

QA4. Justified (published study or analysis of data) [objective criteria]

#### Are the data appropriate for the selected methodological approach?

QA5. Clearly described and reproducible

#### Are issues in data

QA6. Clearly discussed and acknowledged

QA7. Accounted for in chosen methodological approach



## Doubling/halving time- TBD

#### Is the methodological/statistical approach suitable (how the data is used)?

QA1. Clear and reproducible

QA2. Robust and appropriate for the aim [subjective criteria]

#### Are the assumptions appropriate (input parameters/assumptions – what goes into the methodology)? 

QA3. Clear and reproducible

QA4. Justified (published study or analysis of data) [objective criteria]

#### Are the data appropriate for the selected methodological approach?

QA5. Clearly described and reproducible

#### Are issues in data

QA6. Clearly discussed and acknowledged

QA7. Accounted for in chosen methodological approach



## Attack rates

#### Is the methodological/statistical approach suitable (how the data is used)?

QA1. Clear and reproducible
> This means that the method used to estimate / count the numerator (number of infected people) is clearly stated as well as the population used for the denominator (e.g. population of a country)

QA2. Robust and appropriate for the aim [subjective criteria]
> Is the denominator sensible for the population they are reporting the attack rate for. Are they likely to be missing cases?

#### Are the assumptions appropriate (input parameters/assumptions – what goes into the methodology)? 

QA3. Clear and reproducible
> Have they specified assumptions they made for the method used to estimate attack rate? If they counted (the number of infected people) is it appropriate?

QA4. Justified (published study or analysis of data) [objective criteria]
> Assumptions should be justified by reasonable explanation and/or a citation.

#### Are the data appropriate for the selected methodological approach?

QA5. Clearly described and reproducible
> They should clearly describe where the data have come from, how to access them if they are public, and what information is in the data.

#### Are issues in data

QA6. Clearly discussed and acknowledged
> There should be acknowledgement of potential biases in the sampling method, data collection, missing data, etc.

QA7. Accounted for in chosen methodological approach
> These biases should be adjusted for in the analysis.




## Reproduction number

#### Is the methodological/statistical approach suitable (how the data is used)?

QA1. Clear and reproducible
> Are there enough equations / reference to methodological papers / code to reproduce the analysis.

QA2. Robust and appropriate for the aim [subjective criteria]
> For example,
> 1.	if using exponential growth rate, is this done over short enough periods that growth can be assumed exponential.
> 2.	if using a compartmental model, were assumptions about parameters varying or not over time reasonable (e.g. if estimating Rt did the model assume beta to be constant over time, which would implicitly assume decline in Rt is due to saturation).
> 3.	if fitting a model to incidence data, did they fit to cumulative incidence (BAD!).

#### Are the assumptions appropriate (input parameters/assumptions – what goes into the methodology)? 

QA3. Clear and reproducible
> Are assumptions and parameter values used as inputs (e.g. the generation time distribution for a branching process model) clearly stated?

QA4. Justified (published study or analysis of data) [objective criteria]
> For example,
> 1.	if estimating R0, were appropriately justified assumptions made about initial levels of immunity.
> 2.	if deriving Re from growth rate or branching process/renewal equation type approach, were parameters assumptions e.g. distribution of the generation time or serial interval justified with a reference to a trusted source?
> 3.	if using a compartmental model, were parameters e.g. duration of incubation and infectious period either estimated as part of the study or fixed to a value with a reference to a trusted source?

#### Are the data appropriate for the selected methodological approach?

QA5. Clearly described and reproducible
> For example,
> 1.	Timeseries data (used in most methods): is it clear where these come from (e.g. how were case identified / tested).
> 2.	Genomic data: how did they select the sequences analysed and what was the sequencing strategy among cases.
> 3.	Contact tracing data: how were contacts identified, what time frame (e.g. within X days of symptoms) / type of contact (e.g. how long you need to have been together for / indoor / outdoor etc) was used to define contacts.

#### Are issues in data:

QA6. Clearly discussed and acknowledged
> Among the most critical issues (but not exclusively) is case reporting varied over time -> this will affect R estimates if not accounted for so important to check this. This may be due to changing case definitions over time, or more active case findings over certain periods, or changes in care seeking behaviours. For real-time analyses, delays in reporting may also be a problem to accurately estimate recent Rt. Could also be issues with genomic data not being representative of all cases.
> e.g. is there a sentence in the discussion stating that case reporting may have varied over time and this could have affected Rt estimates in such and such ways?

QA7. Accounted for in chosen methodological approach
> e.g. did they do a sensitivity analysis to check how different reporting over two time periods may have affected Rt estimates?


## Overdispersion

#### Is the methodological/statistical approach suitable (how the data is used)?

QA1. Clear and reproducible
> A clear and precise description of the methods; to the same standard as for the modelling of reproduction numbers should be used to assess overdispersion. Sufficient equations and / or references to methodology papers should be provided so that the analysis can be reproduced

QA2. Robust and appropriate for the aim [subjective criteria]
> Apply the same standards as for reproduction numbers but with specific attention to assumptions & modelling of secondary infections. (see example for R above)

#### Are the assumptions appropriate (input parameters/assumptions – what goes into the methodology)?

QA3. Clear and reproducible
> Are all required assumptions and parameter values stated so that the model (given data) could be reproduced?

QA4. Justified (published study or analysis of data) [objective criteria]
> Apply the same standards as for reproduction numbers but with specific attention to assumptions & modelling of secondary infections. (see example for R above)

#### Are the data appropriate for the selected methodological approach?

QA5. Clearly described and reproducible
> Have all data items been well defined? Either data should be publicly available or it should be clearly stated where the data has been taken from / can be obtained from.

#### Are issues in data

QA6. Clearly discussed and acknowledged
> Do authors acknowledged / report any limitations on the data or discuss data quality. (this may mostly arise if papers use overdispersion to characterise NPIs)

QA7. Accounted for in chosen methodological approach
> Are these limitations addressed in the methodology or is the potential impact mentioned?




## Relative contributions

#### Is the methodological/statistical approach suitable (how the data is used)?

QA1. Clear and reproducible
> This means enough equations / reference to methodological papers / code to reproduce the analysis.

QA2. Robust and appropriate for the aim [subjective criteria]
> I don't think there are gold standard approaches for this as for say the reproduction number, so look for references to published methodologies or simulation studies validating findings.

#### Are the assumptions appropriate (input parameters/assumptions – what goes into the methodology)?

QA3. Clear and reproducible
> Are assumptions and parameter values used as inputs (see Reproduction number section for examples) clearly stated?

QA4. Justified (published study or analysis of data) [objective criteria]
> For example, if the analysis relies on using a compartmental model with multiple transmission routes (such as human to human (h2h) and animal to human (a2h)):
> 1. were parameters e.g. duration of incubation and infectious period either estimated as part of the study or fixed to a value with a reference to a trusted source?
> 2. were parameters related to the relative magnitude of h2h vs a2h estimated as part of the study (ideal) or assumed (not ideal as this would mean the output relative contribution directly reflects assumptions about these parameters), and if assumed, were the input parameter values justified (not ideal but maybe ok) or not (bad).

#### Are the data appropriate for the selected methodological approach?

QA5. Clearly described and reproducible
> For example, is it clear how human and animal cases were identified / tested. For genomic data, how did they select the sequences analysed and what was the sequencing strategy among human and animal cases. For contact tracing data: how were contacts with other humans and with animals identified, what time frame (e.g. within X days of symptoms) / type of contact (e.g. how long you need to have been together for / indoor / outdoor etc) was used to define contacts.

#### Are issues in data
QA6. Clearly discussed and acknowledged
> See section on reproduction number.

QA7. Accounted for in chosen methodological approach
> See section on reproduction number.


## Delays (human and/or mosquito) 

#### Is the methodological/statistical approach suitable (how the data is used)?

QA1. Clear and reproducible
> Do the authors clearly state how human delays are calculated, which may be 
> * (A) by fitting a mathematical or statistical model (e.g., transmission models, survival models, other statistical models) to previously-reported data (e.g., cases, hospital admission/occupancy/discharges, deaths) or 
> * (B) statistical analysis of directly-collected experimental or real-world data (e.g., repeated virologic swabbing of infected individuals, contact tracing data)?

QA2. Robust and appropriate for the aim [subjective criteria]
> * A&B: Is the authors' (A) fitted mathematical/statistical model or (B) statistical analysis sufficiently sophisticated and considers parameter uncertainty and heterogeneity (e.g. heterogeneity of human delays wrt. age, symptoms) at least to some extent? 
> * B: Is the (B) method of data collection appropriate (e.g., the viral test used and its accuracy)?

#### Are the assumptions appropriate (input parameters/assumptions – what goes into the methodology)?

QA3. Clear and reproducible
> See QA4.

QA4. Justified (published study or analysis of data) [objective criteria]
> * A: Are the mathematical/statistical model assumptions and other input parameters clearly outlined and appropriate?
> * B: mark as not applicable.

#### Are the data appropriate for the selected methodological approach?

QA5. Clearly described and reproducible
> * A: Are the previously reported data used for model fitting clearly defined and described (e.g., cases, hospital admission/occupancy/discharges, deaths)?
> * B: Are the data collected clearly defined and described (e.g. viral load for infectious period)?

#### Are issues in data

QA6. Clearly discussed and acknowledged
> See QA7.

QA7. Accounted for in chosen methodological approach
> * A&B: Is the bias towards the identification of severe cases discussed and accounted for? 
> * A: In previously reported data, are possible changes in definitions over time (e.g., changing hospital admission criteria) and the under-reporting or delay in reporting cases/hospitalisations/deaths discussed and accounted for? 
> * B: In directly collected data, are possible biases discussed and accounted for (e.g., correction of backward-looking contact tracing)?



## Zika congenital syndrome (microcephaly)/miscarriage probability: 

#### Is the methodological/statistical approach suitable (how the data is used)?

QA1. Clear and reproducible
> Does the study clearly define the numerator and denominator used to calculate the probability of Zika congenital syndrome (ZCS) or miscarriage?
> Is the outcome explicitly defined in the Methods section (e.g., ZCS overall, microcephaly only, miscarriage, stillbirth, pregnancy loss)?

QA2. Robust and appropriate for the aim [subjective criteria]
> Was the study specifically designed to estimate the probability of ZCS and/or miscarriage following Zika virus infection during pregnancy?
> Is the study design appropriate to support probability estimation (e.g., cohort-based rather than case series of selected pregnant women)?

#### Are the assumptions appropriate (input parameters/assumptions – what goes into the methodology)?

##### Mark QA3-QA4 as not applicable. Raw probability estimates do not rely on model parameters or assumptions beyond the observed numerator and denominator.

#### Are the data appropriate for the selected methodological approach?

QA5. Clearly described and reproducible
> Is the study design clearly described (e.g., prospective cohort, retrospective cohort)?
> Is the denominator restricted to confirmed Zika-infected pregnant women?
> Is the numerator clearly defined (e.g., number of infants with ZCS/microcephaly, number of miscarriages, stillbirths, or total pregnancy losses)?

#### Are issues in data

QA6. Clearly discussed and acknowledged
> Are key data limitations discussed (e.g., limitation of confirmatory test used, loss to follow-up, outcome misclassification, incomplete pregnancy outcomes)?

QA7. Accounted for in chosen methodological approach
> In most cases, is the probability reported as a simple ratio of numerator to denominator (raw probability)?
> If multiple outcomes are reported (e.g., live birth with ZCS, miscarriage, stillbirth), is the denominator updated appropriately to reflect changes in the population at risk?



## Severity

#### Is the methodological/statistical approach suitable? (how the data is used)

QA1. Clear and reproducible
> This means enough equations / reference to methodological papers / code to reproduce the analysis. This will usually be a version of dividing deaths/cases. Note for this question we aren’t worried about the data itself used i.e. right-censoring or how these cases were found
.

QA2. Robust and appropriate for the aim [subjective criteria]
> Have the authors explicitly accounted for cases with unknown final status/right-censoring in their methodology? If the methodology relies on using:
> * Datasets in which final status for all cases is already known, then Yes. This must be stated explicitly. Do not try to infer this from context.
> * Datasets in which the cases have not yet recovered or died, authors should account for this either by calculating deaths / (deaths + recovered), i.e. ignoring those with currently unknown status, or by using more sophisticated methods to infer what the final status of these cases would be using time-to-death and time-to-recovery distributions – then Yes.
> * Datasets in which it is clear the final outcome for all cases is not known, but no adjustments are made for this - then No.
> * Datasets in which it is unclear if there are people with unknown status, and authors calculate deaths / cases – then No.

#### Are the assumptions appropriate (input parameters/assumptions – what goes into the methodology)?

QA3. Clear and reproducible
> Where authors have tried to account for right censoring (if appropriate) and so have estimated how many of remaining cases will die/recover – the method they use for this is stated clearly including what their assumptions are on time-to-death and time-to-recovery distributions.

QA4. Justified (published study or analysis of data) [objective criteria]
> Continuing on from Q3, the method authors use to infer final status of cases is well-sourced, they have cited the source paper for delay distributions and/or explained why it is appropriate.

#### Are the data appropriate for the selected methodological approach?

QA5. Clearly described and reproducible
> Use of aggregated case and death data is not appropriate unless they explicitly account for aggregated recovered data (see QA2). Authors should state they used line-list information for which they could observe for each case if they recovered or died or unclear, or specify that their calculation did account for those with unknown final status, or that all final statuses were recorded.

#### Are issues in data

QA6. Clearly discussed and acknowledged
> Authors may discuss:
> * Right-censoring issues, as above
> * Selection bias issues, i.e. if their case denominator is representative – what was their protocol for finding cases? If hospital surveillance, denominator will be smaller than the real number of cases leading to an overestimate.

QA7. Accounted for in chosen methodological approach
> Authors may have:
> * In the case of right-censoring, used statistical inference of final status of cases as mentioned above (or simply calculated deaths / (deaths + recovered) which is also valid)
> * In the case of using biased denominators such as hospitalised cases i.e. only seeing the most severe cases, adjusted their CFR estimate to account for this e.g. multiplication by hospitalisation rate



## Seroprevalence

#### Is the methodological/statistical approach suitable (how the data is used)?

QA1. Clear and reproducible
> For the approach to be clear and reproducible, they should report the specific test used, which antibody/antibodies (IgG/IgM) the test looked for, and should be cited.

QA2. Robust and appropriate for the aim [subjective criteria]
> For it to be robust, ideally there should be descriptions of validity/reliability of the test (i.e. has this test been independently evaluated?). Ideally, the serological tests should be validated instruments. The numerator and denominator and confidence intervals around the percentage estimate should be reported. These ideas are based on [Bobrovitz et al 2020](https://doi.org/10.1101/2020.05.10.20097451). The use of neutralisation assays are important for robustness.  

#### Are the assumptions appropriate (input parameters/assumptions – what goes into the methodology)?

##### Mark QA3-QA4 as not applicable. This question should not be applicable for seroprevalence.

#### Are the data appropriate for the selected methodological approach?

QA5. Clearly described and reproducible
> It is important that the sample size and the sampling method are described in the text. If sampling was not random, then this should be either stated or adjusted for in the analysis. The study sample should be described in detail (i.e. gender, location, etc.).

#### Are issues in data

QA6. Clearly discussed and acknowledged
> Potential biases should be mentioned, such as coverage bias from differential response rates by group, non-representative samples, etc.

QA7. Accounted for in chosen methodological approach
> Analyses should adjust for biases identified above. If no potential biases were identified above, then this is probably a 'No', as no data are perfect.




## Risk factors

#### Is the methodological/statistical approach suitable (how the data is used)?

QA1. Clear and reproducible
> This means that the statistical analysis they've done to produce risk factor estimates could be reproduced - they've published their model equations, assumptions made, transformations of data, etc.

QA2. Robust and appropriate for the aim [subjective criteria]
> Are they accounting for other variables? Is it an adjusted analysis? Would not say that an unadjusted raw estimate would be considered robust unless that was the aim.

#### Are the assumptions appropriate (input parameters/assumptions – what goes into the methodology)?

QA3. Clear and reproducible
> Have they specified assumptions they made for the method used to estimate risk factors? This question may not really be relevant in certain situations as well.

QA4. Justified (published study or analysis of data) [objective criteria]
> Assumptions should be justified by reasonable explanation and/or a citation.

#### Are the data appropriate for the selected methodological approach?

QA5. Clearly described and reproducible
> They should clearly describe where the data have come from, how to access them if they are public, and what information is in the data.

#### Are issues in data

QA6. Clearly discussed and acknowledged
> There should be acknowledgement of potential biases in the sampling method, data collection, missing data, etc.

QA7. Accounted for in chosen methodological approach
> These biases should be adjusted for in the analysis.