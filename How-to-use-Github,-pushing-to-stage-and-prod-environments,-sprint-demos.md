Ensure that you have git installed.

Execute `git clone https://github.com/gcivil-nyu-org/match-a-pet.git` to setup local repo on your machine.

> ### **Steps to follow for working on your branch and pushing to develop(staging environment):**

* `git checkout main`
* `git pull origin main`
* `git checkout -b <BranchName>` - Ideally, branch name would be Github Issue Number prefixed with SWE, for example, `git checkout -b SWE-20`
* Complete all changes as mentioned in the issue and then push(ONLY push files/ folders to git that you change, DO NOT push all or do merge)
* `git add <filename>`
* `git commit -m "SWE-xxx add your comment here"`
* `git push origin <BranchName>:<BranchName>`
* PR review process - Once you push the changes, you will get a link to create a PR in the git response. Please use this link to create a PR to merge the changes on your branch to develop. As a reviewer, it is incumbent on you to look at a few things: 
  * Ensure files submitted are only the ones needed by the submitter
  * Ensure testing has been done for the code being checked in
  * Think of the negative test scenarios that the change may need to handle
* Once this PR is reviewed and approved, we would then deploy the code on develop branch to Heroku which would act as as our staging environment.

> ### **Steps to follow for pushing to main(production environment):**

* If everything on the staging environment looks good, then create a PR to merge develop into main.
* Once this PR is reviewed and approved, we would deploy the code on main branch to Heroku which would act as our production environment. 
* Prepare sprint demo for production. 


