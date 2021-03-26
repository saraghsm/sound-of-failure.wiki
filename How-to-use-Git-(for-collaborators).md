# How to use GitHub (for collaborators)

## The general workflow

1. **Fork the main repository:**

    1. Navigate to the repo page (https://github.com/saraghsm/sound-of-failure) 
    2. You will see a button in the upper right corner that says `Fork`. The number next to that button tells you how many times the repo has already been forked.
    3. After you fork the repo, you will see a copy of it in your account. Navigate to your repo page. The url should look something like this: https://github.com/[YOUR_USER_NAME]/sound-of-failure

2. **Clone that fork to your local computer:** 

    1. Using the `git clone` command, you can make a working copy of the repository for you: `git clone https://github.com/[YOUR_USER_NAME]/sound-of-failure` 
    2. Change to the working directory, if you are not already there: `cd sound-of-failure`

3. **Developing code:** The master branch should always be deployable. To make sure it is kept deployable, create new branches for new features. Work from the new branch, develop, test, develop, test, until you are happy, then merge the new branch into the master branch of the main repo, and then you can delete it. **IMPORTANT:** Always make sure that your local repository is completely up to date with the main repository before you start working on your patch, by using `git pull`.

    1. Create a topic branch: `git checkout -b [branch-name]`
    2. You are now in your new branch and can start coding. Make local commits in two steps: `git add [file-name]` to add the changed files to a staging area, and `git commit -m "[a-commit-message]"` to commit the staging area. Commit messages should be informative yet concise. You can commit code locally anytime, to make it easy to rollback to a known development snapshot. A general rule is that you `git add` frequently and `git commit` when you have finished something that allows your code to work. 
    3. Push your changes, once your development is finished and tested: `git push`. This will copy your changes from your local repository back to your fork. Don't forget to `git pull` before pushing!!!

4. **Submit a pull request:** Now the changes are in your fork, but you want to suggest them as updates to the main repository of the project. To do this, you submit a pull request. 

    1. Navigate to your forked repo page (https://github.com/[YOUR_USER_NAME]/sound-of-failure). You should see the branch you just pushed up, in a yellow bar at the top of the page, and there should be a `Compare & pull request` button. Alternatively, from the drop-down `Branch: [a-branch-name]` menu you can select the branch you just pushed up, and then you will have a `Pull request` and a `Compare` button on the right hand side.
    2. When you click on `Compare & pull request`, you will be taken to the `Open a pull request` page. You can write a brief description of what you have changed. Then click on the `Reviewers` tab and select whoever has the code ownership or must review the code, and then click on `Create pull request`.

5. Alternative to step (4): You can navigate to your forked repo page (https://github.com/[YOUR_USER_NAME]/sound-of-failure), click on `Pull requests` and click on the `New pull request` button to begin the pull request. You should choose your fork ([YOUR_USER_NAME]/sound-of-failure) as the `base` and the original repository (saraghsm/sound-of-failure) as the `head`. Then continue as step 4.

6. **Merge a Pull Request:** Assuming you are the person in charged, you will have a notification that someone has assigned you as a reviewer. Click on `Add your review` button, or go to `Pull requests`. If you wish to review the changes and communicate with the person who made them, click on `Submit review` on the `Review changes` drop-drown, and your review will now exist as a comment on the pull request thread. If you are happy with everything, click on `Merge pull request` at the bottom of the pull request, and then click on the `Confirm merge` button. You will then see the message “Pull request successfully merged and closed”, and a button to `Delete branch` which you should click on.

## Other useful git commands

* `git status` : Show modified files in working directory, staged for your next commit. Take advantage of this command as much as possible!
* `git diff` : diff of what is changed but not staged
* `git branch` : List your branches. A `*` will appear next to the branch that you are currently in.
* `git checkout` : Switch to another branch
* `git log` : Show all commits in the history of current branch
* `git log branchB..branchA` : Show the commits on branchA that are not on branchB
* `git diff branchB...branchA` : Show the diff of what is in branchA that is not in branchB
* `git stash` and `git stash pop`: See [this](https://www.atlassian.com/git/tutorials/saving-changes/git-stash) for example

## Solving conflicts

TBC

![Source: Colin Williams, NEON](https://user-images.githubusercontent.com/76955800/111358522-b843ec00-868a-11eb-8e18-080a2bffd8d5.png) 

Image Source: Colin Williams, NEON