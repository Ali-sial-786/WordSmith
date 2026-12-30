# For AI agents working in this repository

## Tests: only what is needed

The owner's rule: run only the tests for what a change touches, plus the few that are always necessary.
GitHub Actions minutes are limited, and several projects share them.

* Run those tests in your own session first. That uses no GitHub minutes.
* Push once they pass, not after every small step.
* On GitHub, the whole test suite runs only when it is started by hand (`workflow_dispatch`).
* When you add or change a workflow, start it only for the files it is about (`paths:`), and let a new push cancel the test run before it (`concurrency` with `cancel-in-progress: true`). If a workflow here runs more than is needed, limit it the next time you work here.
* Publishing a site or building an app is necessary: leave that as it is.
* This rule chooses which tests run. It is never a reason to delete, skip or weaken one.
