Ensure that you have git installed.

Execute `git clone https://github.com/gcivil-nyu-org/match-a-pet.git` to setup local repo on your machine.

Steps to follow for working on your branch and pushing to main:

1. `git checkout main`
2. `git pull origin main`
3. `git checkout -b <BranchName>` - Ideally, branch name would be Github Issue Number prefixed with SWE, for example, `git checkout -b SWE-20`
4. Complete all changes as mentioned in the issue and then push(ONLY push files/ folders to git that you change, DO NOT push all or do merge)
5. `git add <filename>`
6. `git commit -m "SWE-xxx add your comment here"`
7. `git push origin <BranchName>:<BranchName>`
8. PR review process - Once you push the changes, you will get a link to create a PR in the git response. Please use this link to create a PR. As a reviewer, it is incumbent on you to look at a few things: 
 * Ensure files submitted are only the ones needed by the submitter
 * Ensure testing has been done for the code being checked in
 * Think of the negative test scenarios that the change may need to handle


