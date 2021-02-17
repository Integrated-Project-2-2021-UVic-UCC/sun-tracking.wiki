# Repository

## Git commands, clients and tools

An introduction to **Git** is presented [Git introduction](git_tools)

## Custom GitFlow: Create personal develop branches

The following guidelines should be followed to create new branches in this repository:

* The repository main branch is the `develop` branch. It is protected and an aproved **merge-request** is needed to merge a feature branch with it. 
* The `master` branch is a protected branch that will be used for release versions. 

To contribute in the developments the starting procedure will be:

* Create your personal develop branch

  `user-name/develop`

<pre>$ git checkout -b [user-name/develop]</pre>
<pre>$ git push [remote_name] [user-name/develop]</pre>

The branch `user-name/develop` is going to be your particular **workspace** inside of the repository that you must keep updated with the main `develop` branch.

* Create your **feature-branches** using the same nomenclature `user-name/feature_branch_name`. 


## Workflow

The [Feature Branch](https://www.atlassian.com/git/tutorials/comparing-workflows#feature-branch-workflow) workflow has been adopted for this project. So the standard procedure would be:

* Create a **feature-branch** for any feature we want to develop or bug we want to fix
* Work on the feature-branch and commit/push changes to that branch

When it is time to do merge, if the developed feature is solving a bug or do you want to share it as a main feature:

* Make a **merge-request** to main `develop` branch of the repository
* Interact with other developers and comments
* After approval, merge the branch

If it is a particular development, you can decide to merge it only to your `user-name/develop` branch.

* **Delete** the branch when finished

## Feature Branches

Clear definition and correct management of the branches are very important in order to successfully apply the feature branch workflow. Some hints for good practice are:
* Choose descriptive but not too long names like `feature-io-write-element` but **not** `feature-io-writing-the-new-developed-element-block-in-code`
* Use dash "-" for separating words
* use standard prefixes:
    * `issue` for changes related to a given issue (#123) usually for small tasks. (like `issue-123`)
    * `test`  for experimental branch will won’t be merged. (like `test-my-stupid-idea`)
    * `feature` for new developments or enhancements. Or when deals with different issues. (like `feature-necessary-and-requested`)

* **Delete** the branch if there is no specific reason to keep it

## Community tasks

The community members (regardless of being developer or not) are highly encouraged to actively participate in the community tasks in order to improve the overall experience of the project. Following actions are welcomed:
* Frequently check for issues and merge-requests
    * Comments are welcomed 
    * Avoid unnecessary noise
* Participate in code review of merge-requests
    * Try to be kind and constructive

* Use the issue system for report a bug or propose a new feature/enhancement
    * Self assigning an issue is a way of announcing your ongoing work and get feedback.





