Please see the examples below for some more clarification. Note that we generally extract data as written in the text, even if it appears that there are errors (terminology or otherwise). In this case, extract as written, leave a note on the article form and bear this in mind for the quality assessment.


### Example 1: Parameter Value Type
Your study states that R0 has mean 2.37 (95% CI = 1.92 – 2.54) and standard deviation 0.37 +/- 0.12 standard error. Here you would extract two separate parameters, as follows.

**Add parameter data**
You would choose R0 in the drop down at the top

**Parameter 1 (left hand side in Access): Mean**
Type in 2.37 to the "parameter value" box and choose “mean” as the "parameter value type". Because a confidence interval is a set of two paired values describing variation, below in the "Parameter uncertainty" section you would use the Parameter Uncertainty – paired boxes. From the uncertainty type drop down you would choose 95% CI. Then you would enter 1.92 in the "lower" value box, and 2.54 in the "upper" value box. 

**Parameter 2 (right hand side in Access): standard deviation**
Type in 0.37 to the "parameter value" box and choose “sd” as the "parameter value type". Because here there is a single value describing variation, you would use the "Parameter Uncertainty – single type" box; from the drop down menu there you would choose Standard Error (SE). Often, the paper will not specify the uncertainty type specifically (e.g. standard error), in which case, we leave the "Parameter Uncertainty – single type" box blank. Lastly, in the "Parameter uncertainty - single value" box, you would enter 0.12.

### Example 2: Distributions
Most instances of distributions to extract are straightforward and recorded using "parameter 1" and "parameter 2" above, along with the relevant distribution. A more complicated instance is that of _over-dispersion parameters_ as we need to capture slightly different amounts of information, depending on the underlying model.


**_E.g. 1:_** _Superspreading and the effect of individual variation on disease emergence_ [doi:10.1038/nature04153]: “For the Singapore outbreak, the maximum-likelihood estimate k^ is 0.16 (90% confidence interval 0.11–0.64), indicating an underlying distribution of n that is highly overdispersed“.   
**Parameter 1:**
Parameter Type: Overdispersion; 
Parameter Value: 0.16; 
Parameter Value Type: Mean;
Parameter uncertainty (paired): 0.11 - 0.64; 
Parameter uncertainty type (paired): CI90%;
Method: Renewal Equation / Branching Process (_THIS IS VERY IMPORTANT TO CAPTURE_)


**_E.g 2:_** _Modeling Heterogeneity in Direct Infectious Disease Transmission in a Compartmental Model_ [doi:10.3390/ijerph13030253]: This example is more complicated to extract 
<img width="643" alt="image" src="https://user-images.githubusercontent.com/26151931/233593838-09766da8-e97b-46e8-986c-80a733cc3b73.png">

**Parameter 1: (time period prior to NPIs)**
Parameter Type: Overdispersion; 
Parameter Value: 1.1882 × 10−5; 
Parameter Value Type: Mean;
Parameter Range: 8.4123 × 10−6 - 6.1781 × 10−5; 
Parameter uncertainty - single: 5.75 × 10−6;
Parameter uncertainty - single type (paired): standard deviation;
Method: Compartmental Model (_THIS IS VERY IMPORTANT TO CAPTURE_);
Start date: 7 Mar 2003;
End date: 20 Apr 2003;
capture of remaining standard context parameters

**Parameter 2: (time period with NPIs)**
Parameter Type: Overdispersion; 
Parameter Value: 2.6311 × 10−11; 
Parameter Value Type: Mean;
Parameter Range: 1.0130 × 10−12 - 1.1585 × 10−9; 
Parameter uncertainty - single: 1.4077 × 10−10;
Parameter uncertainty - single type (paired): standard deviation;
Method: Compartmental Model (_THIS IS VERY IMPORTANT TO CAPTURE_);
Start date: 20 Apr 2003;
End date: 4 Jun 2003;
capture of remaining standard context parameters

**Parameter 3:**
Parameter Type: per capita rate at which two specific individuals come into effective contact per
unit time $\beta$ ; 
Parameter Value: 0.5459; 
Parameter Value Type: Mean;
Parameter Range: 0.3525 - 0.6109; 
Parameter uncertainty - single: 0.0335;
Parameter uncertainty - single type (paired): standard deviation;
Method: Compartmental Model (_THIS IS VERY IMPORTANT TO CAPTURE_);

**Parameter 4:**
Parameter Type: Human delay - latend period;    
Parameter Value: 0.1456; 
Parameter Value Type: Mean;
Parameter Range: 0.1429 - 0.2130; 
Parameter uncertainty - single: 0.0095;
Parameter uncertainty - single type (paired): standard deviation;
Method: Compartmental Model (_THIS IS VERY IMPORTANT TO CAPTURE_);

**Parameter 5:**
Parameter Type: Human delay - infectious period;   
Parameter Value: 0.2064; 
Parameter Value Type: Mean;
Parameter Range: 0.1407 - 0.2366; 
Parameter uncertainty - single: 0.0118;
Parameter uncertainty - single type (paired): standard deviation;
Method: Compartmental Model (_THIS IS VERY IMPORTANT TO CAPTURE_);

### Example 3: Serology

**_E.g 1:_** _Repeated serology_

“Seroprevalence in 2003 was 4.2%. We repeated the serological survey in 2013, two years after the last outbreak, and found seroprevalence was 8.9%. All tests were conducted using IgG”. Here you would extract twice.
**Parameter 1:**
Seroprevalence – IgG; Value = 4.2; unit = percentage (%). 
Method specifics: timing = “pre-outbreak”
You would then in the parameter context section do the following:
Sample size = number of samples tested in 2003, use the survey dates for the 2003 survey for the start and end points here.
**Parameter 2:**
Then do the same for the 2013 survey. Seroprevalence – IgG; Value = 8.9; unit = percent. 
Method specifics timing = “post-outbreak”  
You would then in the parameter context section do the following:
Sample size = number of samples tested in 2013, use the survey dates for the 2013 survey for the start and end points here.

**_E.g 2:_** _Neutralisation tests_

ELISA tests are prone to cross-reactivity so often positive results are confirmed via a plaque reduction neutralisation test (PRNT). However, PRNTs are expensive and require specific equipment, and so often only all positive tests and a subset of the negative tests are sent for this testing. 
For example, consider a serosurvey in which there were 100 ELISA tests conducted of which 10 were positive. 20 samples - all 10 positive tests and 10 randomly-selected ELISA-negative tests - are tested via PRNT. This returns 5 positives overall, corresponding to a seroprevalence of 25%. To extract this you would select the following:
Seroprevalence - PRNT; value = 25; unit = percentage (%); numerator = 5; denominator = 20. 


### Example 4: Parameter context
Based upon this paper which we used as an example for test extraction:
https://journals.plos.org/plosntds/article?id=10.1371/journal.pntd.0004622
This was the survey of children of Ebola survivors. In this study they went house to house. Here, in the parameter context the extraction would look as follows:
Setting: Household based
Group: Household contacts of survivors
