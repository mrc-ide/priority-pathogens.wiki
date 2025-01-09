# General advice

* Create a new branch for your pathogen.
* Structure R scripts as follows: 1) inputs; 2) analysis; 3) outputs.
* Make small pull requests often rather than leaving it until you have a huge number of changes. 
* Comment your code as much as possible, even if it seems like overkill.
* Don’t be shy in asking for help if you need it.

# Do

* Merge into the main branch often. A good rule of thumb is to do it in logical chunks. For instance, when one orderly task is ready and running, you should merge into main. The longer you work on your own branch, the more difficult it is to reconcile your work with the developments on main.
* Before raising a PR, first merge main into your local branch. Reconcile any conflicts locally, push the reconciled files on github and raise a PR. This makes it easier to review the PR.
* Keep a note of the expected outputs from your work. This means making a note of the latest orderly run with which you are happy. If someone else edits a piece of code relevant to your work, we can then check that the outputs have not changed. Ideally, we would automate this process, but until that happens, we will do these checks manually.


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