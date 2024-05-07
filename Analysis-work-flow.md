This document provides an overview of the PERG analysis workflow as discussed at the Hackathon on 11 April 2024. This is not set in stone, but we should work according to this document until we as a group decide to update it. 

We have two packages related to this project:

* [priority-pathogens](https://github.com/mrc-ide/priority-pathogens): although a public repository, this is where we perform our pathogen analyses and not intended to be public-facing. This is not currently an R package. 
* [epireview](https://github.com/mrc-ide/epireview): our public-facing R (data) package which has two components: the cleaned data  and functionality to view and interrogate the data.

We can think of priority-pathogens as a use case of epireview. When developing in epireview, we must always be mindful of the fact that this should be a standalone R package and thus we want to minimise dependencies on other packages.

Here we outline the steps in the process for pathogen teams in producing their analyses for each pathogen. Note throughout that we are working in [orderly2](https://github.com/mrc-ide/orderly2). 

Please see example workflow scripts from the [Ebola](https://github.com/mrc-ide/priority-pathogens/blob/main/ebola_workflow.R) and [Lassa](https://github.com/mrc-ide/priority-pathogens/blob/main/lassa_workflow.R) teams for reference, and look at Figures 1 and 2 at the end of this document for example schematics.

# General advice

* Create a new branch for your pathogen.
* Structure R scripts as follows: 1) inputs; 2) analysis; 3) outputs.
* Make little pull requests often rather than leaving it until you have a huge number of changes. 
* Comment your code as much as possible, even if it seems like overkill.
* Don’t be shy in asking for help if you need it.

# Read databases into R and cleaning 
* Work undertaken in priority-pathogens. 
* Databases are kept on Teams (DIDE – WP/outbreaks/databases/). Database files will never be made public.
* Data should not be made public until the corresponding preprint has been published thus should remain off of both github repos. 

There is already an extensive amount of code to do this, specifically:

* [db_extraction](https://github.com/mrc-ide/priority-pathogens/tree/main/src/db_extraction)
> Produces csv files of extracted information stratified by extraction type (article, model, outbreak, parameter) and whether single or double extracted.
* [db_double](https://github.com/mrc-ide/priority-pathogens/tree/main/src/db_double) 
> Identifies double extracted data and whether or not they match.
* [db_compilation](https://github.com/mrc-ide/priority-pathogens/blob/main/src/db_compilation/orderly.R)
> Combines single and double extraction databases together. 
* Each function has pathogen-specific logic can be added to for new pathogen (e.g. specific cleaning tasks).
* This is high-level cleaning, there will likely be further cleaning downstream for specific analyses/tasks.


