We are doing the quality assessment on an article basis. However, bear in mind that we may not be extracting parameters from every article, e.g. it may only be an outbreak or a (theoretical) model.
+ If *only* outbreak data is extracted from an article, please select 'YES' for QA question 5 (data clearly described) and NA for all other QA questions
+ If *only* model data is extracted from an article (for a model not fitted to data), please answer QA questions 1-4 (on methodology and assumptions) and 'NA' for questions 5-7 (on data)

If parameters are extracted from an article, please consult the relevant section(s) below.


# Reproduction number

Is the methodological/statistical approach suitable? (how the data is used)  
* Q1. Clear and reproducible 
> this means enough equations / reference to methodological papers / code to reproduce the analysis
* Q2. Robust and appropriate for the aim [subjective criteria] 
> For example, 
> 1. if using exponential growth rate, is this done over short enough periods that growth can be assumed exponential; 
> 2. if using a compartmental model, were assumptions about parameters varying or not over time reasonable (e.g. if estimating Rt did the model assume beta to be constant over time, which would implicitly assume decline in Rt is due to saturation)
> 3. if fitting a model to incidence data, did they fit to cumulative incidence (BAD !)

Are the assumptions appropriate? (input parameters/assumptions – what goes into the methodology)  
* Q3. Clear and reproducible
> are assumptions and parameter values used as inputs (e.g. the generation time distribution for a branching process model) clearly stated?
* Q4. Justified (published study or analysis of data) [objective criteria]
> For example, 
> 1. if estimating R0, were appropriately justified assumptions made about initial levels of immunity.
> 2. if deriving Rt from growth rate or branching process type approach, were parameters assumptions e.g. distribution of the generation time or serial interval justified with a reference to a trusted source?
> 3. if using a compartmental model, were parameters e.g. duration of incubation and infectious period either estimated as part of the study or fixed to a value with a reference to a trusted source?
  
Are the data appropriate for the selected methodological approach?
* Q5. Clearly described and reproducible
> For example, 
> 1. Timeseries data (used in most methods): is it clear where these come from (e.g. how were case identified / tested)
> 2. Genomic data: how did they select the sequences analysed and what was the sequencing strategy among cases
> 3. Contact tracing data: how were contacts identified, what time frame (e.g. within X days of symptoms) / type of contact (e.g. how long you need to have been together for / indoor / outdoor etc) was used to define contacts

Are issues in data 
> The most critical issue I foresee is case reporting varied over time --> this will affect R estimates if not accounted for so important to check this. This may be due to changing case definitions over time, or more active case findings over certain periods, or changes in care seeking behaviours. 
> For real-time analyses, delays in reporting may also be a problem to accurately estimate recent Rt.
> Could also be issues with genomic data not being representative of all cases.
* Q6. Clearly discussed and acknowledged
> e.g. a sentence in the discussion stating that case reporting may have varied over time and this could have affected Rt estimates in such and such ways
* Q7. Accounted for in chosen methodological approach
> e.g. did they do a sensitivity analysis to check how different reporting over two time periods may have affected Rt estimates

# CFR
Is the methodological/statistical approach suitable? (how the data is used) 
* (1) Clear and reproducible 

> This means enough equations / reference to methodological papers / code to reproduce the analysis. 
This will usually be  a version of dividing deaths/cases. Note for this question we aren’t worried about the data itself used i.e right-censoring or how these cases were found  

* (2) Robust and appropriate for the aim [subjective criteria] 
> Have the authors explicitly accounted for cases with unknown final status/right-censoring in their methodology? If the methodology relies on using: 
> - Datasets in which final status for all cases is already known, then Yes. 
> - Datasets in which the cases have not yet recovered or died, authors should account  for this either by calculating deaths / (deaths + recovered), i.e. ignoring those with currently unknown status, or by using more sophisticated methods to infer what the final status of these cases would be using time-to-death and time-to-recovery distributions – then Yes. 
> - Datasets in which it is clear the final outcome for all cases is not known, but no adjustments are made for this - then No. 
> - Datasets in which it is unclear if there are people with unknown status, and authors calculate deaths / cases – then No. 

Are the assumptions appropriate? (input parameters/assumptions – what goes into the methodology) 
* (3) Clear and reproducible 
> Where authors have tried to account for right censoring (if appropriate), and so have estimated how many of remaining cases will die/recover – the method they use for this is stated clearly including what their assumptions are on time-to-death and time-to-recovery distributions. 

* (4) Justified (published study or analysis of data)[objective criteria] 
> Continuing on from Q3, the method authors use to infer final status of cases is well-sourced, they have cited the source paper for delay distributions and/or explained why it is appropriate. 

Are the data appropriate for the selected methodological approach?  
* (5) Clearly described and reproducible 
> Use of aggregated case and death data is not appropriate unless they explicitly account for aggregated recovered data (see Q2). Authors should state they used line-list information for which they could observe for each case if they recovered or died or unclear, or specify that their calculation did account for those with unknown final status, or that all final statuses were recorded. 

* Are issues in data:
* (6) Clearly discussed and acknowledged 
> Authors may discuss: 
> - Right-censoring issues, as above 
> - Selection bias issues, i.e if their case denominator is representative – what was their protocol for finding cases? If hospital surveillance, denominator will be smaller than the real number of cases leading to an overestimate. 

* (7) Accounted for in chosen methodological approach  
> Authors may have: 
> - In the case of right-censoring, used statistical inference of final status of cases as mentioned above (or simply calculated deaths / (deaths + recovered) which is also valid) 
> - In the case of using biased denominators such as hospitalised cases i.e only seeing the most severe cases, adjusted their CFR estimate to account for this e.g multiplication by hospitalisation rate

# Mosquito / vector delays

TO BE UPDATED

# Genomics

Is the methodological/statistical approach suitable? (how the data is used)  
* Clear and reproducible 
> this means enough information / reference to methodological papers / code to reproduce the analysis
> Used software/programs/packages should be named.
> If it's a Bayesian analysis, priors should be described.
* Robust and appropriate for the aim [subjective criteria] 
> Maximum likelihood and Bayesian phylogenetic approaches are more robust than distance-based or parsimonious approaches. 

Are the assumptions appropriate? (input parameters/assumptions – what goes into the methodology)  
* Clear and reproducible
> are assumptions and parameter values used as inputs clearly stated?
> Look for: nucleotide substitution model, molecular clock assumptions, and underlying demographic process (eg, coalescent or birth-death)
* Justified (published study or analysis of data) [objective criteria]
> Each assumption should be justified or referenced.
> Look for preliminary or sensitivity analyses that help support chosen assumptions.
> Model selection is ideal, but not required.
> Assumptions that are overly simplified and outdated: strict molecular clock, constant coalescent, JC or F81 substitution models
  
Are the data appropriate for the selected methodological approach?
* Clearly described and reproducible
> For example, 
> 1. Is data collection and selection described? How were samples chosen for sequencing? If publicly available/previously published data used, where were these obtained and how were sequences selected (inclusion/exclusion criteria, sampling)
> 2. Is the breadth of included sequences appropriate for the research question? Are there enough sequences to answer the question? The analysis might include broader selection of sequences than you might expect.
* Are issues in data 
* * Clearly discussed and acknowledged
> e.g. a sentence in the discussion stating how selection of chosen sequences might effect results.
* * Accounted for in chosen methodological approach
> e.g. did they quality check the publicly available data?

# Relative contributions

Is the methodological/statistical approach suitable? (how the data is used)  
* Clear and reproducible 
> this means enough equations / reference to methodological papers / code to reproduce the analysis
* Robust and appropriate for the aim [subjective criteria] 
> I don't think there are gold standard approaches for this as for say the reproduction number, so look for references to published methodologies or simulation studies validating findings

Are the assumptions appropriate? (input parameters/assumptions – what goes into the methodology)  
* Clear and reproducible
> are assumptions and parameter values used as inputs (see Reproduction number section for examples) clearly stated?
* Justified (published study or analysis of data) [objective criteria]
> For example, if the analysis relies on using a compartmental model with multiple transmission routes (such as human to human (h2h) and animal to human (a2h)):
> 1. were parameters e.g. duration of incubation and infectious period either estimated as part of the study or fixed to a value with a reference to a trusted source?
> 2. were parameters related to the relative magnitude of h2h vs a2h estimated as part of the study (ideal) or assumed (not ideal as this would mean the output relative contribution directly reflects assumptions about these parameters), and if assumed, were the input parameter values justified (not ideal but maybe ok) or not (bad). 
  
Are the data appropriate for the selected methodological approach?
* Clearly described and reproducible
> For example, is it clear how human and animal cases were identified / tested. For genomic data, how did they select the sequences analysed and what was the sequencing strategy among human and animal cases. For contact tracing data: how were contacts with other humans and with animals identified, what time frame (e.g. within X days of symptoms) / type of contact (e.g. how long you need to have been together for / indoor / outdoor etc) was used to define contacts
* Are issues in data 
* * Clearly discussed and acknowledged
* * Accounted for in chosen methodological approach
> see section on reproduction number

# Risk factors

Is the methodological/statistical approach suitable? (how the data is used)  
* Clear and reproducible
> This means that the statistical analysis they've done to produce risk factor estimates could be reproduced - they've published their model equations, assumptions made, transformations of data, etc. 
* Robust and appropriate for the aim [subjective criteria]  
> Are they accounting for other variables? Is it an adjusted analysis? Would not say that an unadjusted raw estimate would be considered robust unless that was the aim. 


Are the assumptions appropriate? (input parameters/assumptions – what goes into the methodology)  
* Clear and reproducible
> Have they specified assumptions they made for the method used to estimate risk factors? This question may not really be relevant in certain situations as well. 
* Justified (published study or analysis of data) [objective criteria]
> Assumptions should be justified by reasonable explanation and/or a citation. 

  
Are the data appropriate for the selected methodological approach?
* Clearly described and reproducible
> They should clearly describe where the data have come from, how to access them if they are public, and what information is in the data. 
* Are issues in data 
* * Clearly discussed and acknowledged
> There should be acknowledgement of potential biases in the sampling method, data collection, missing data, etc. 
* * Accounted for in chosen methodological approach
> These biases should be adjusted for in the analysis. 

# Attack rates

Is the methodological/statistical approach suitable? (how the data is used)  
* Clear and reproducible
> This means that the method used to estimate / count the numerator (number of infected people) is clearly stated as well as the population used for the denominator (e.g. population of a country)
* Robust and appropriate for the aim [subjective criteria]  
> Is the denominator sensible for the population they are reporting the attack rate for.  Are they likely to be missing cases? 


Are the assumptions appropriate? (input parameters/assumptions – what goes into the methodology)  
* Clear and reproducible
> Have they specified assumptions they made for the method used to estimate attack rate?  If they counted is it appropriate?
* Justified (published study or analysis of data) [objective criteria]
> Assumptions should be justified by reasonable explanation and/or a citation. 

  
Are the data appropriate for the selected methodological approach?
* Clearly described and reproducible
> They should clearly describe where the data have come from, how to access them if they are public, and what information is in the data. 
* Are issues in data 
* * Clearly discussed and acknowledged
> There should be acknowledgement of potential biases in the sampling method, data collection, missing data, etc. 
* * Accounted for in chosen methodological approach
> These biases should be adjusted for in the analysis. 

# Overdispersion
Is the methodological/statistical approach suitable? (how the data is used)  
* Clear and reproducible

> A clear and precise description of the methods; to the same standard as for the modelling of reproduction numbers should be used to assess overdispersion. Sufficient equations and / or references to methodology papers should be provided so that the analysis can be reproduced 

* Robust and appropriate for the aim [subjective criteria]  

> Apply the same standards as for reproduction numbers but with specific attention to assumptions & modelling of secondary infections. (see example for R above)

Are the assumptions appropriate? (input parameters/assumptions – what goes into the methodology)  
* Clear and reproducible

> Are all required assumptions and parameter values stated so that the model (given data) could be reproduced?

* Justified (published study or analysis of data) [objective criteria]

> Apply the same standards as for reproduction numbers but with specific attention to assumptions & modelling of secondary infections. (see example for R above)
  
Are the data appropriate for the selected methodological approach?
* Clearly described and reproducible

> Have all data items been well defined? Either data should be publicly available or it should be clearly stated where the data has been taken from / can be obtained from. 

* Are issues in data 

* * Clearly discussed and acknowledged

> Do authors acknowledged / report any limitations on the data or discuss data quality. (this may mostly arise if papers use overdispersion to characterise NPIs)

* * Accounted for in chosen methodological approach

> Are these limitations addressed in the methodology or is the potential impact mentioned? 


# Human delays
Is the methodological/statistical approach suitable? (how the data is used)  
* Clear and reproducible

**Do the authors clearly state how human delays are calculated, which may be (A) by fitting a mathematical or statistical model (e.g., transmission models, survival models, other statistical models) to _previously-reported data_ (e.g., cases, hospital admission/occupancy/discharges, deaths) or (B) statistical analysis of _directly-collected experimental or real-world data_ (e.g., repeated virologic swabbing of infected individuals, contact tracing data)?**

* Robust and appropriate for the aim [subjective criteria]  

**Is the authors' (A) fitted mathematical/statistical model or (B) statistical analysis sufficiently sophisticated and considers parameter uncertainty and heterogeneity (e.g. heterogeneity of human delays wrt. age, symptoms) at least to some extent? Is the (B) method of data collection appropriate (e.g., the viral test used and its accuracy)?**

Are the assumptions appropriate? (input parameters/assumptions – what goes into the methodology)  
* Clear and reproducible
* Justified (published study or analysis of data) [objective criteria]

**Are the (A) mathematical/statistical model assumptions and other input parameters clearly outlined and appropriate? This is N/A for (B)**

Are the data appropriate for the selected methodological approach?
* Clearly described and reproducible

**Are the (A) previously-reported data used for model fitting clearly defined and described (e.g., cases, hospital admission/occupancy/discharges, deaths)? Are the (B) data collected clearly defined and described (e.g. viral load for infectious period)?**

* Are issues in data 
* * Clearly discussed and acknowledged
* * Accounted for in chosen methodological approach

**Is the bias towards the identification of severe cases discussed and accounted for? In (A) previously-reported data, are possible changes in definitions over time (e.g., changing hospital admission criteria) and the under-reporting or delay in reporting cases/hospitalisations/deaths discussed and accounted for? In (B) directly-collected data, are possible biases discussed and accounted for (e.g., correction of backward-looking contact tracing)?**


# Seroprevalence
Is the methodological/statistical approach suitable? (how the data is used)  
* Clear and reproducible

> For the approach to be clear and reproducible, they should report the specific test used, which antibody/antibodies (IgG/IgM) the test looked for, and should be cited.

* Robust and appropriate for the aim [subjective criteria]  
> For it to be robust, ideally there should be descriptions of validity/reliability of the test (i.e. has this test been independently evaluated?). Ideally, the serological tests should be validated instruments. The numerator and denominator and confidence intervals around the percentage estimate should be reported. These ideas are based on [Bobrovitz et al 2020](https://doi.org/10.1101/2020.05.10.20097451).

  
Are the assumptions appropriate? (input parameters/assumptions – what goes into the methodology)  
* Clear and reproducible
* Justified (published study or analysis of data) [objective criteria]

> These questions should not be applicable for seroprevalence.
  
Are the data appropriate for the selected methodological approach?
* Clearly described and reproducible
> It is important that the sample size and the sampling method are described in the text. If sampling was not random, then this should be either stated or adjusted for in the analysis. The study sample should be described in detail (i.e. gender, location, etc.). 

* Are issues in data 
* * Clearly discussed and acknowledged
> Potential biases should be mentioned, such as coverage bias from differential response rates by group, non-representative samples, etc. 

* * Accounted for in chosen methodological approach
> Analyses should adjust for biases identified above. If no potential biases were identified above, then this is probably a 'No', as no data are perfect. 
