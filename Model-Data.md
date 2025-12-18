## NB
+ We are only filling out **one model data form per article**, which captures the characteristics of **all models used within the article**. All of the below options are therefore multiple-tick boxes to allow capture of all information across models.
+ We are only considering **dynamic transmission models**. We do not include any regression-only analyses for forecasting or any other models where transmission is not modelled mechanistically.
+ If the model is compartmental but is not featured in the three options (SIS, SEIR or SIR) please select other. There is no option to add additional frameworks and **this is intentional**.
+ We are extracting **everything as presented** in the paper, **even if you think it's an error by the author(s)**. Please mark the paper down in quality assessment and make a note about this in the notes.
+ **DO NOT use commas in any field**. If you need to separate items within a field, please use a **semi-colon**.

## Model extraction
* Model type – select from compartmental, branching process (or a renewal equation), agent-individual based, other or unspecified.

**NB**: A **branching process** is a stochastic model describing how each infection generates a random number of secondary infections, often following a negative binomial distribution (i.e. with parameters R0 and k for overdispersion). Generation times are key to branching processes and will often be discrete, and likely implicit, although some key models (including Anne’s) can use continuous, overlapping generation times, in which case the generation time will likely be explicit. To identify a branching process model, look for the offspring distribution (e.g. Poisson, geometric, negative binomial), details on generation time, textual indicators such as superspreading or offspring variance, and **recursive generation equations** e.g.

$$
I_{n+1} = \sum_{i=1}^{I_n} X_i
$$

Where

X_i~Offspring distribution(R_0,k,…)

**NB**: A renewal equation is similar to a branching process model, in that it is incidence driven, and depends on a specified generation time, often using a kernal or delay distribution, but is normally deterministic. Look for an equation that looks like:
I_t=∑_τ▒〖I_(t-τ) w_τ R_(t-τ) 〗
Where R(t) (or R effective - Re) is multiplicative and w_τrepresents the generation time distribution.
	Stochastic or deterministic - we are extracting whether the model is stochastic, deterministic, or both, if explicitly stated in the paper. Otherwise leave blank.
	Transmission route – tick all that apply from: airborne or close contact (no direct contact), human to human (direct contact), vector/animal to human, sexual, unspecified.
	If “Vector-animal to human” is selected, specify the kind of vectors/animals that are included in the model from Vector – mosquito, Vector – tick, Animal – domestic, Animal - wild. Tick all that apply.
	Compartmental type - if the model is compartmental but is not featured in the four options (SIS, SIR, SEIR, or SEIR-SEI (for vector/animal-human models only)) please select other. There is intentionally no option to add additional frameworks.
	Uncertainty was considered: is there any evidence of uncertainty being considered in the model? This could be in a number of different ways: if the model is stochastic; if multiple models were considered; are different values for the same parameter considered (e.g. sensitivity analyses, Bayesian analysis via prior distribution) 
	Spatial model – does the model have a spatial component?
	Spillover included – does the model explicitly model spillover, e.g. by including an animal reservoir component, contribution to the force of infection from zoonosis 
	Seasonality included – does the model include any seasonal patterns?
	Vertical vector transmission (transovarian/parent-to-offspring) included – was transmission from the vector parent to offspring modelled? This is important in RVF, where vertical transmission allows dormant eggs to carry the virus, which may then hatch during flooding, causing outbreaks.
	Assumptions - there may be numerous assumptions, please extract all of them. Assumptions should be described explicitly, this can include assumptions that are clear from any model equations (e.g. homogenous mixing). Do not infer assumptions that are not clearly defined.
	Theoretical model - tick this box when none of the models were fitted to data. Do not extract parameters from papers where they are not fitting any models to data.
	Intervention type - there may be multiple interventions implemented in the model. Please tick all that apply.
	Code is available – yes/no
	Coding language - choose from R, Python, Matlab, Julia, C++, other
	Is data used for model available – choose from yes (as an attachment, with a DOI, on github, on another platform), not available or unspecified.
	README included – yes/no
NB: Use existing options that fulfils the model you are extracting as far as possible. This will help massively in post-processing.
