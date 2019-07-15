Welcome to the dsmodels wiki!

We are following the [master-develop](http://nvie.com/posts/a-successful-git-branching-model/) branching model, with the exception that feature branches may be pushed to origin.

Checklist for reviewing pull requests into Development:
* Load on a different machine
* Document (ctrl-shift-d)
* Clean and Rebuild
* Check Package (ctlr-shift-e)
* pkgdown::build_site()
* Check documentation
* Review changes on GitHub

Additional checklist for release versions:
* Test as above on Windows and Linux machines
* Run through CRAN checklist (elaborate)
* Update version number

After releases:
* Update webpage
