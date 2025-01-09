# General advice

* Create a new branch for your pathogen.
* Structure R scripts as follows: 1) inputs; 2) analysis; 3) outputs.
* Make small pull requests often rather than leaving it until you have a huge number of changes. 
* Comment your code as much as possible, even if it seems like overkill.
* Don’t be shy in asking for help if you need it.
* Do NOT edit the data in the databases once extractions are complete. Consider the databases to be ``locked''. There will inevitably be mistakes in data extraction that need to be corrected, but after we have completed extractions, any edit to the data should happen in the code to ensure our data processing workflow is auditable. 


# Do

* Merge into the main branch often. A good rule of thumb is to do it in logical chunks. For instance, when one orderly task is ready and running, you should merge into main. The longer you work on your own branch, the more difficult it is to reconcile your work with the developments on main.
* Before raising a PR, first merge main into your local branch. Reconcile any conflicts locally, push the reconciled files on github and raise a PR. This makes it easier to review the PR.
* Keep a note of the expected outputs from your work. This means making a note of the latest orderly run with which you are happy. If someone else edits a piece of code relevant to your work, we can then check that the outputs have not changed. Ideally, we would automate this process, but until that happens, we will do these checks manually.
* Make small orderly tasks.
* Make plots in a separate task to decouple plotting logic from the data processing/cleaning code. For instance, you can have a `zika-reproduction-number` task and a `zika-reproduction-number-figs` task. Similarly for other parameters.


# Don't

* use a long chain of mutate statements as in 
``` 
## Don't do this, it makes debugging very difficult 
mydata <- mydata |> 
  mutate(...) |>
  mutate(...) |>
 ...
  mutate(...)
```
This makes debugging extremely difficult when something goes wrong.
* copy code across orderly tasks. If you copy a big chunk of code into your task, then any bug in the original code now needs to fixed in two separate places, and there is every chance that the person fixing the bug will not be aware of all the copies of the code floating around. 