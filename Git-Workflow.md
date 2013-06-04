[This page](http://learn.github.com/p/) should get you started with git.

# Conventions
1. We don't fork the repository. We all work on the same.
2. **master** branch (the default) should always be in a stage to do a **deploy**. Examples should work, unit tests should run without failure and linting (gjslint/jshint) should be ok.
3. You never work on **master** directly. Instead, you always work on a **feature branch** with a descriptive name using underscores, starting with dev_* (e.g. dev_oauth2_scopes).
3. We use [*pull requests*](https://help.github.com/articles/using-pull-requests) to get changes from feature branches into master. Pull requests are created on github.com.
4. A pull request is reviewed by a team member of the other camp (c2c <-> swisstopo/dev <-> swisstopo/data) to distribute code knowledge.

# One time preparation
1. Clone repository

    git clone git@github.com:geoadmin/mf-chsdi3.git

# Your daily working routing
## Create new branch
To start a new feature branch (make sure you are on master with git checkout master). You can name it whatever you like:

    git branch dev_new_feature
    git checkout dev_new_feature

or the short version:

    git checkout -b dev_new_feature

## Work on branch
Do some changes. To commit the changes to the branch

    git commit -m "my message here" .

The . at the end will add all changes to the commit. If you want to be specific, do

    git add <files to add to commit seperated by spaces>
    git commit -m "my message here"

Not that there is no . at the end.

## To publish your branch

    git push origin dev_new_feature

[Tip: commit early and often](http://sethrobertson.github.com/GitBestPractices/)

## Keep your branch in sync with latest changes in master
Do this on a regular basis (e.g every morning). First pull in changes from github.

    git pull

Make sure you are on your feature branch:

    git checkout my_new_feature

Rebase your branch with master ([Read about rebasing here](http://git-scm.com/book/en/Git-Branching-Rebasing)

    git rebase master

Publish

    git push origin dev_new_feature

Note: if rebasing results in conflicts, it's wiser to use merge instead.

## When you need feedback or your work on the branch is finished, open a pull request on github
Hop to github and [create a pull request](https://help.github.com/articles/using-pull-requests)

## Delete branch
You can delete your local branch with:

    git branch -d dev_new_feature

To delete the branch on github:

    git push origin --delete dev_new_feature

or delete the branch directly under the pull request.

Note: all your commits on your branch will end up in master. There is a way to avoid that and make a nice, clean single commit of all your branch changes to master. For those interested, [you can read the **On Sausage Making** part here.](http://sethrobertson.github.com/GitBestPractices/) and [here.](http://sethrobertson.github.com/GitPostProduction/gpp.html)

# 2 or more people working in a published branch
* **Do not rebase commits that you have pushed to a public repository.**. In other words, if 2 people will work on the same branch, replace **rebase** with **merge** in the above routine.

# Continous integration
TO BE DONE for chsdi3
* Continous integration runs our buildout, including linting (gjslint/jshint), javascript unit tests using karma/phantomjs and nosetests. Configuration is in .travis.yml file in the root of our project.

* Travis will launch a new build on every push, for every branch. What is also nice: it also does this on pull requests and the result is directly visible on the pull request build. (You have to wait >6 minutes for the build to complete and to be visible on the pull request page)

* If you want to avoid that a given push results in a new build, you can do it by adding [ci skip] to one of the commit messages: http://about.travis-ci.org/docs/user/how-to-skip-a-build/

* Overview over all builds: https://travis-ci.org/geoadmin/mf-next