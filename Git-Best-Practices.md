## Table of Contents
[Branch Naming](#branch-naming)  
[Commit Messages](#commit-messages)  
[Updating Your Repository/Branch](#updating-repo-branch)  
[Pushing And Integrating Your Branch](#pushing-and-integrating)  

<a name="branch-naming"/>

## Branch Naming

Since there will be multiple people working the same repositories, everyone should be working in their own development branches. Each branch should be targeted toward one specific issue and should be named in the following format:

`{github username}-{associated issue number}`

Including the issue number in the branch name facilitates discussion of features and bug fixes. It allows the code authors to communicate what they are working on in greater detail and allows fellow developers to ask questions and post comments. 

For example:

* `jimde-1`
* `AkifManzoor124-420`

Branches that are not associated with an issue number should follow the following format:

`{github username}-{one to four word description}`

For example:

* `jimde-testing-build-script`

<a name="commit-messages"/>

## Commit Messages

Commit messages should follow the 50/72 style:

* The first line should be a short summary of your commit, with a maximum of 50 characters. The end of the summary should also contain the issue number surrounded by brackets and a pound sign.
* The second line should be empty.
* Following lines can contain a more detailed description of your changes, in multiple paragraphs if necessary. Lines must wrap at 72 characters.

Commit message summaries should also follow an imperative/present tense, ie. using add instead of added.

> Describe your changes in imperative mood, e.g. "make xyzzy do frotz" instead of "[This patch] makes xyzzy do frotz" or "[I] changed xyzzy to do frotz", as if you are giving orders to the codebase to change its behaviour.

Example:

```
Add build script (#42)

Manually compiling an image, checking serial ports,
then flashing the ESP board is a long and repetitive process.
Add a build script to automate some of the testing process.
```

<a name="updating-repo-branch"/>

## Updating Your Repository/Branch

Git repositories can be simply updated with `git pull`. If you have existing commits, perform the following instead: `git pull --rebase`. If you're working on your own development branch and want to pull in changes from the master branch, perform the following:

```
git checkout master
git pull
git checkout {your branch name}
git rebase master
```

<a name="pushing-and-integrating"/>

## Pushing And Integrating Your Branch

You should not push commits directly to the master branch. Development should be done on your own development branch, and integrated into the master branch using a pull request. Please select the `squash and merge` or `rebase and merge` options when creating your pull request. Pull requests require approval from at least one reviewer, ideally including the initial file author.
