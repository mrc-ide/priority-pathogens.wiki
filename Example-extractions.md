Please see the example extractions below for some further clarification on the extraction process. Note that we extract data as written in the article, even if it appears that there are errors (terminology or otherwise). In this case, extract as written, leave a note on the article form and bear this in mind for the quality assessment.

## Full example paper extraction
This extraction is based on the example from training by Thom Rawson, using the following paper:

Xiao Z, Li Y, Chen R, Li S, Zhong S, Zhong N. A retrospective study of 78 patients with severe acute respiratory syndrome. Chin Med J (Engl). 2003 Jun;116(6):805-10. PMID: 12877784.

### User details

First, fill in your name, email address, and declare that you will perform extractions accurately (we will use Thom's name and email address for this example):

<img width="643" alt="REDCap - username" src="https://github.com/user-attachments/assets/c31e5a31-8069-4d7d-9ecb-9326793e2067" />

### Article details

Then fill out key article detail:

<img width="643" alt="REDCap - article" src="https://github.com/user-attachments/assets/999c6f4b-4ca2-4ce3-aab0-e0e0a4482224" />

### Models and outbreaks

This paper contains no models or outbreaks to extract, so tick the appropriate boxes:
<img width="643" alt="REDCap - model" src="https://github.com/user-attachments/assets/0f1b2362-af55-48e2-a9b5-89a63f7036d5" />
<img width="643" alt="REDCap - outbreak" src="https://github.com/user-attachments/assets/b2ba90d9-6cdc-4c79-a7b9-e02bc01909ac" />


### Parameter 1: Incubation period

The paper states:
"A history of close contact was reported in 56 cases (71.8%), of whom, **incubation periods were available in 17 cases (1-5 days, mean 2.4 $$\pm$$1.5 days)**."

We can therefore extract the incubation period mean (**2.4**) and range (under variability, **1-5*). We can also extract what we think is a measure of uncertainty (**1.5**), although the text does not describe exactly what measure this is:

<img width="643" alt="REDCap - parameter 1 - parameter" src="https://github.com/user-attachments/assets/1a218a38-0910-4f34-9265-9df7f754ae88" />

The sample size for this parameter is also given (**17**), but we can search the paper for other contextual information as found in the introduction and methods:

"A patient from **Guangdong province** ..." - Introduction.

"A total of **78 cases** with SARS in **Guangdong** were admitted to **GIRD (Guangzhou Institute of Respiratory Diseases)** between **December 22, 2002 and near the end of March 2003** ... The patients comprised **42 men and 36 women**, **aged 20-75**" - Methods.

This gives us contextual information, including sex (**both male and female**), total sample size (**78**), setting (**Hospital based**), group (**"cases with SARS"**, implies **"persons of interest"**), age (**2-75**), location (**Guangdong**), location type (**province**), survey context (**December 22, 2002 to an unknown date near the end of March 2003**). Please note that the incubation period is based on **a subset of 17 individuals** and we do not have the age or sex breakdown for this subset, and cannot therefore extract these fields for this parameter. Nor do we have the day of the last sampling date, so we can extract only the month and year for this date (**xx-03-2003**).

<img width="643" alt="REDCap - parameter 1 - Context - a" src="https://github.com/user-attachments/assets/92ed5a4c-bcfd-4a26-a30b-a23cc8512a0c" />

...

<img width="643" alt="REDCap - parameter 1 - Context - b" src="https://github.com/user-attachments/assets/145825e2-1e06-4b0f-a5a7-280491397caf" />

### Parameter 2: Time in care

The text says: "The **hospital stay** of the **78 cases** was **(23.1 +- 11.9) days (ranged 5-78 d)**."

We can, again, extract the mean (**23.1**), range (**5-78**), and unknown uncertainty measure (**11.9**):

<img width="643" alt="REDCap - parameter 2 - parameter" src="https://github.com/user-attachments/assets/48b8c9f8-35d0-4e67-9be1-1051786dcece" />

Note that we can now use the full sample size (78), with sex (both) and age (2-75) information:

<img width="643" alt="REDCap - parameter 2 - context" src="https://github.com/user-attachments/assets/5e63aff3-5fce-4b98-9905-176dd8e9ce03" />


### Parameter 3: Severity - case fatality ratio (CFR)

"Seventy-one patients were cured and ... **9%**". Some of the text cannot be seen here, but in the abstract it also says:

"**Seven patients** who developed ARDS complicated with multiple organs dysfunction syndrome (MODS) **died**."

From which we can (slightly) infer **7 died** from a sample of **78** which is about **9%**, and extract the CFR. Note that we can also extract the numerator and denominator, separately.

<img width="643" alt="REDCap - parameter 3 - parameter" src="https://github.com/user-attachments/assets/8e98795b-48a8-4518-a587-844e7dead598" />

The sample context is the same as for parameter 2.

### Parameter 4: Risk factor (1: significant)

Table 1 identifies the significance of acute lung injury (ALI) according to underlying diseases using a chi-squared test.
Table 2 similarly reports the significance of age and neutrophils as risk factors of ALI.

We can extract these as risk factors where we interpret ALI as the risk factor outcome (**severe disease**), and extract underlying disease (**comorbidity**), age, and neutrophils (**other**) as the risk factors. The tests performed were chi-squared tests and t-tests which are not adjusted tests.

<img width="643" alt="REDCap - parameter 4 - parameter" src="https://github.com/user-attachments/assets/5e30f42b-8556-49f1-8f03-2b76f3d4b57d" />

We also want to extract the non-significant risk factors, but do so as a separate parameter.

### Parameter 4: Risk factor (2: non-significant)

Table 2 reports that lymphocytes are not a significant risk factor for ALI. We can extract this under **other** as follows.

<img width="643" alt="REDCap - parameter 5 - parameter" src="https://github.com/user-attachments/assets/9b9a6449-dea4-4be4-acdb-2fd5e3810ad4" />

### QA

Finally, we perform the quality assessment. We must consider the QA guidance for each parameter extracted (human delays, severity and risk factors) and decide if the QA questions can be answered for each of these extractions. The paper meets the criteria for all described, but does not examine possible biases in the data and therefore fails QA6 and QA7.

<img width="643" alt="REDcap - qa" src="https://github.com/user-attachments/assets/2edf46c5-b0ad-4fa8-82f2-c302f35351cf" />




## Example 1: Uncertainty and variability
Your study states that R0 has mean 2.37 (95% CI = 1.92 – 2.54) and standard deviation 0.37 +/- 0.12 standard error. Our extraction tool allows us to extract the uncertainty around the mean (the 95% CI), the variability of the data (SD) and the uncertainty around the variability of the data (SE of the SD). You would extract these in a single parameter form, as follows:

#### Parameter section:
* _Parameter type_: Reproduction number (Basic R0)
* _Parameter value_: 2.37
* _Parameter value type_: Mean

#### Uncertainty section:
* _Single_: leave blank
* _Paired_:
    * _Type_: CI95%
    * _Lower value_: 1.92
    * _Upper value_: 2.54

#### Variability section:
* _Would you like to add associated parameter?_: Yes
* _Parameter - value type_: Standard Deviation
* _Parameter – single value_: 0.37

#### Variability uncertainty:
* _Would you like to extract variability uncertainty?_: Yes
* _Parameter uncertainty_: Single
    * _Type_: Standard Error (SE)
    * _Value_: 0.12




## Example 2: Parameter distributions

Most instances of distributions to extract are straightforward and recorded using the distribution section, specifying the relevant distribution, "parameter A" and "parameter B". A more complicated instance is that of over-dispersion parameters as we need to capture slightly different amounts of information, depending on the underlying model.

**E.g. 2a**: Superspreading and the effect of individual variation on disease emergence [doi:10.1038/nature04153]: “For the outbreak, the maximum-likelihood estimate k^ is 0.16 (90% confidence interval 0.11–0.64), indicating an underlying distribution of n that is highly overdispersed”. The paper states that it uses a branching process model.

#### Parameter section:
* _Parameter type_: Overdispersion
* _Parameter value_: 0.16
* _Parameter value type_: Mean

#### Uncertainty section:
* _Single_: leave blank
* _Paired_:
    * _Type_: CI90%
    * _Lower value_: 0.11
    * _Upper value_: 0.64

#### Reproduction number/overdispersion section:
* _Method_: Renewal equation/branching process.


**E.g 2b**: Modeling Heterogeneity in Direct Infectious Disease Transmission in a Compartmental Model [doi:10.3390/ijerph13030253]: This example is more complicated to extract. The paper states that it captures heterogeneity before and after 20th April, when non-pharmaceutical interventions (NPIs) were implemented, and which we capture in the **parameter context** section.

<img width="643" alt="image" src="https://user-images.githubusercontent.com/26151931/233593838-09766da8-e97b-46e8-986c-80a733cc3b73.png">

### Parameter form 1

#### Parameter section:
* _Parameter type_: Overdispersion
* _Parameter value_: 1.882
* _Parameter exponent_: -5
* _Parameter range of central estimates_: 
    * _Lower value_: 8.4123
    * _Upper value_: 6.1781
* _Parameter value type_: Mean

#### Uncertainty section:
* _Single_:
    * _Type_: Standard Deviation
    * _Value_: 5.75

#### Context section:
* _Context – survey_:
    * _Start date_: 07-03-2003
    * _End date_: 20-04-2003

#### Notes: Uncertainty Standard Deviation and Parameter Range lower value have an exponent of 10-6 (different from the mean which is 10-5).



### Parameter form 2

#### Parameter section:
* _Parameter type_: Overdispersion
* _Parameter value_: 2.6311
* _Parameter exponent_: -11
* _Parameter range_: 
    * _Lower value_: 1.0130
    * _Upper value_: 1.1585
* _Parameter value type_: Mean

#### Uncertainty section:
* _Single_:
    * _Type_: Standard Deviation
    * _Value_: 1.4077

#### Reproduction number/overdispersion section:
* _Method_: Compartmental Model

#### Context section:
* _Context_ – survey:
    * _Start date_: 20-04-2003
    * _End date_: 04-06-2003

#### Notes: Parameter Range and uncertainty values have different exponents from the mean (which is -11): Range Lower (-12), Upper (-9), Standard deviation (-10).

### Parameter form 3

#### Parameter section:
* _Parameter type_: Human delay – latent period
* _Parameter value_: 0.1456
* _Parameter range_: 
    * _Lower value_: 0.1429
    * _Upper value_: 0.2130
* _Parameter value type_: Mean

#### Uncertainty section:
* _Single_:
    * _Type_: Standard Deviation
    * _Value_: 0.0095

#### Reproduction number/overdispersion section:
* _Method_: Compartmental Model.

### Parameter form 4

#### Parameter section:
* _Parameter type_: Human delay – infectious period
* _Parameter value_: 0.2064
* _Parameter range_: 
    * _Lower value_: 0.1407
    * _Upper value_: 0.2366
* _Parameter value type_: Mean

#### Uncertainty section:
* _Single_:
    * _Type_: Standard Deviation
    * _Value_: 0.0118

#### Reproduction number/overdispersion section:
* _Method_: Compartmental Model.


## Example 3: Serology (delineating pre/post outbreak serology and neutralisation assays)

**E.g. 3a**: Repeated serology: “Seroprevalence in 2003 was 4.2%. We repeated the serological survey in 2013, two years after the last outbreak, and found seroprevalence was 8.9%. All tests were conducted using IgG”. Here you would extract using two parameter forms to capture each seroprevalence estimate in turn.

### Parameter form 1

#### Parameter section:
* _Parameter type_: Seroprevalence - IgG
* _Parameter value_: 4.2
* _Parameter value unit_: Percentage (%)

Then we record the estimate-specific detail in the context section: e.g. sample size in 2003, and 2003 survey dates.

#### Context section:
* _Context – timing_: pre-outbreak

### Parameter form 2

#### Parameter section:
* _Parameter type_: Seroprevalence - IgG
* _Parameter value_: 8.9
* _Parameter value unit_: Percentage (%)

Then record the estimate-specific detail in the context section: e.g. sample size in 2013, and 2013 survey dates.

#### Context section:
* _Context – timing_: post-outbreak

**E.g. 3b**: Neutralisation tests:
ELISA tests are prone to issues with cross-reactivity, and so depending on the pathogen, positive results may need to be confirmed via a neutralisation assay (e.g. plaque reduction neutralisation test (PRNT); pseudovirus neutralisation test (pPNT)). However, neutralisation tests are expensive and require specific equipment, and so often only all positive tests and a subset of the negative tests are sent for this testing. For example, consider a serosurvey in which there were 100 ELISA tests conducted of which 10 were positive. 20 samples - all 10 positive tests and 10 randomly-selected ELISA-negative tests - are tested via PRNT. This returns 5 positives overall, corresponding to a seroprevalence of 25%. You would extract this as follows: 

### Parameter form 1

#### Parameter section:
* _Parameter type_: Seroprevalence – (whichever was the initial ELISA test)
* _Parameter value_: 10
* _Parameter value unit_: Percentage (%)

#### Ratio, Prevalence, Rate section:
* _Numerator_: 10
* _Denominator_: 100

### Parameter form 2

#### Parameter section:
* _Parameter type_: Seroprevalence - PRNT
* _Parameter value_: 25
* _Parameter value unit_: Percentage (%)

#### Ratio, Prevalence, Rate section:
* _Numerator_: 5
* _Denominator_: 20

#### Notes: Please use the “notes” box to provide further detail on this (e.g. copy and paste text from the paper regarding the neutralisation tests).

## Example 4: Parameter context

Based upon this paper which we used as an example for test extraction: https://journals.plos.org/plosntds/article?id=10.1371/journal.pntd.0004622 This was a survey of children of Ebola survivors. In this study they went house to house to look at how many children were infected and what their outcomes were. Here, in the parameter context the extraction would look as follows: 

#### Context section
* _Setting_: Household based 
* _Group_: Household contacts of survivors
