## Why use pull requests?
Github pull requests are our main means of conducting code reviews: they allow others to review and comment on specific parts of your code.

## How to create a pull request?
Depending on your situation, you will need to follow different steps: 

* If you have already committed the changes that you want reviewed to your main branch: soft reset your repo’s main branch, create a new branch, and commit your code in your new branch. See below link for details:
https://stackoverflow.com/questions/44992641/how-to-undo-commit-put-into-new-branch-then-do-a-pr

* If you have not yet committed any changes you want reviewed to your main branch: create a separate branch (e.g. milestone-3) and switch to it. 
Stay on this branch and commit and push all changes to this new branch (i.e. `git push origin <new-branch-name>`) as you make changes / additions. When you are ready to have the code reviewed, create a pull request on Github from this branch to the `main`/`master` branch of your repository.