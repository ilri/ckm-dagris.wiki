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

## Pull before you Push

The cardinal rule of any git based workflow is:

> Pull before you Push

This takes care of a major issue; multiple changes to the same file otherwise know as [conflicts](https://github.com/ilri/DAGRIS/wiki/_preview#conflicts), that arise while working a team environment. The main problem that this illuminates is the issue of 

## Branching

## Conflicts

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