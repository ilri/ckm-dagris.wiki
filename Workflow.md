This section of the Wiki describes how we plan to do work on this Project. It first describes a normal Git/GitHub workflow and then builds on that to incorporate the concepts of Scrum for managing the project.

# Git/GitHub Workflow 

## Adding Project to Git
A local git is created when project files are added to git by issuing this command in the terminal: (assuming you are in the project root directory)

`git init`

The repository would be placed in a `.git` ( a '.' before a directory name in Linux means it's a hidden folder) directory. At this stage you have an empty repository. To add all your project files run the following command:

`git add .` 

The '.' here signifies all files to be added to the repository. You can also add files individually as follows:

 * `git add README.md` adds a single file to the repository
 * `git add sites/*` adds an entire directory with everything in it

Now all files have been added to git but they haven't been committed yet, we will look into that later.

## Adding Remote GitHub Repository

A **Remote** is a repository that is not located on the development machine. Usually this is located online on GitHub, e.g. [DAGRIS](https://github.com/ilri/DAGRIS). To add this reference to our local git repository run the following command:

`git remote add origin git@github.com:ilri/DAGRIS.git`

This adds the GitHub DAGRIS repository as our `origin` named remote repository. We can have several remote repositories but this would be enough for our purposes. The label `origin` is usually given to the main remote repository.

## Committing Your Changes

Now that we have all our project files added to the repository and referenced a remote repository; it's time to commit our changes to git. Committing to git is similar to checking in work you done in a day and signing it in.

So to a commit your changes run in the terminal 

`git commit -a -m "Initial Commit"`

## Commit Messages

For the initial commit we added a simple commit message `"Initial Commit"` in keeping with tradition. However, commits are very important and can be linked issued opened on GitHub. This feature would be a key aspect on implementing Scrum using GitHub features.

We reference an issue with in commit messages as follows:

`git commit -am "Install and Configure Drupal to support Multisites #23"`

This commit, as indicated by the text, installs and configures Drupal which is a task identified by issue number `#23`. So every commit we make to the repository should **always** be associated with a task which intern is related to a **Sprint Backlog Item**. A **Sprint Backlog Item** is a selected **Product Backlog Item** for a particular sprint. This would be further explained below in the [Issues](https://github.com/ilri/DAGRIS/wiki/Workflow#issues) section.

## Branching and Merging

A Git branch is a copy of the original set of files in the repository (or a copy of a copy) that can be maintained along side the original set or other copies. With branches users can:

* **Switch from one branch to another**: e.g. `git checkout sprint01` takes the person to the **sprint01** code base from whatever branch s/he is on. The new branch could include a different set of files than the original branch commonly referred to as the **master** branch.

* **Merge one branch with another** : e.g. while on **master** branch one could merge the changes from **sprint01** by running this command, `git merge sprint01`. [Branching and Merging](http://git-scm.com/book/en/Git-Branching-Basic-Branching-and-Merging) are two of the strengths of git and we will be using them in our daily workflow.

Although you can do several other things with branches, the two thing mentioned above are more or less the two things we will concern ourselves with.

Branches can exist both on local and remote repository. However, you can have more local branches that you have on your remotes or vice versa. There is no hard and fast rule that states you need to have the same branches on both sides, but it usually always is the case. 

You can also pull from or push to a specific remote repository. However, you can only commit to a remote branch from a local branch of the same exact name, i.e. while you are on the **sprint01** branch you can pull from `origin sprint01` as follows:

`git pull origin sprint01`

and similarly push to `origin sprint01`

`git push origin sprint01`

however, this will not be acceptable to git

`git push origin master`

## Merge Conflicts

If you changed the same part of the same file differently in the two branches you’re merging together, Git won’t be able to merge them cleanly.


## Merging

# GitHub Scrum

## Issues

With the DAGRIS project we have introduced three new more types of labels;

* Project Backlog Items:
* Sprint Backlog Items:
* Tasks:

## Project Backlog

## Scrum Backlog

## Task

## Associate Commits with Tasks

## Closing Issues via Commit Messages