Please see the example extractions below for some further clarification on the extraction process. Note that we extract data as written in the article, even if it appears that there are errors (terminology or otherwise). In this case, extract as written, leave a note on the article form and bear this in mind for the quality assessment.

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


**E.g 2b**: Modeling Heterogeneity in Direct Infectious Disease Transmission in a Compartmental Model [doi:10.3390/ijerph13030253]: This example is more complicated to extract. The paper states that it captures heterogeneity before and after 20th April, when non-pharmaceutical interventions (NPIs) were implementer, and which we capture in the **parameter context** section.

<img width="643" alt="image" src="https://user-images.githubusercontent.com/26151931/233593838-09766da8-e97b-46e8-986c-80a733cc3b73.png">

### Parameter form 1

#### Parameter section:
* _Parameter type_: Overdispersion
* _Parameter value_: 1.8882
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
