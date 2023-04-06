# Continuous Integration / Continuous Deployment Pipeline(s)

The first step of the pipeline is the `run_all` file which is run as a
pre-commit hook automatically.

It runs all shell scripts in `/GitScripts/` locally.
    
## /.github/workflow/main.yml

This is the main file of the GitHub Actions pipeline. It starts the
pipeline when a `push` or a `pull request` happens onto the master
branch.

If there is already a pipeline running from the same source, it is
cancelled, and only the pipeline with the newest changes is run.

The following jobs are run when the pipeline is started:
* setting up the repository ( `setup` )
* check the repo with the scripts in `/GitScripts/` ( `gitscripts` )
* run static checks ( `static` )
* run the editmode tests (no UnityUI needed) ( `test` )
* clean up after the pipeline ( `cleanup` )

