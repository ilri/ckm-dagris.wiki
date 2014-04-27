This section of the Wiki describes how we plan to do work on this Project. The first section, Git Basics, describes git concepts that are part of any git based workflow. Then the next section, git workflow describes the workflow we are to adopt for this project. Finally, an alter version of Scrum, i.e., Github Scrum is described which is what we would be following to manage our project.

Please consider the contents of this is page as a very concise introduction to the world of Git. For further broadening you knowledge and skills be sure to read the following resources:

* [Git documentation](http://git-scm.com/doc)
* [Official **Pro Git** book (free online)](http://git-scm.com/book)
* [Atlassian Git Tutorials](https://www.atlassian.com/git)
* [Git Workflows book by Yan Pritzker](http://documentup.com/skwp/git-workflows-book)
* [Git Cheatsheet from GitHub](https://training.github.com/kit/downloads/github-git-cheat-sheet.pdf)

# Git Basics 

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

Merges don't always happen error free. If you changed the same part of the same file differently in the two branches you’re trying to merge together, Git won’t be able to merge them cleanly. This is called a _Merge Conflict_. To resolve a merge conflict git provides us with a set of tools. My personal choice is, [Meld](http://meldmerge.org/), a visual diff and merge tool targeted at developers. To install `meld` on your system.

`sudo apt-get install meld`

Using this tool one could visually make changes to conflicting files and then save them for committing.

## Pull --rebase

**Always push before you pull!**. This make sure changes that were made by someone else that currently is not found in your local repository to be included first. However, a regular pull from a remote would sometimes need to do an automatic merge commit. These kind of commits can actually be avoided by using a `pull --rebase`, since they do not convey any useful information to others. 

Git allows us to override the default behavior of a `git pull` command by `git pull --rebase` as follows:

`git config --global --bool pull.rebase true` 

# Workflow - GitHub Flow

You are highly encouraged to go through the ["Understanding the GitHub Flow"](https://guides.github.com/introduction/flow/index.html) page. We will be adopting that workflow to our project since it's very well supported in GitHub.

GitHub Flow is primarily based on the concept of branching to implement features and when features are completed the feature implementer opens up a [pull request](https://help.github.com/articles/using-pull-requests), that members of the team can review and merge to the primary branch. This very clean cycle helps teams keep track of changes being made to the primary branch while allowing developers to create branches that they can work with and experiment with the changes that they have made without affecting other people's work. 

A typical workflow with the a more concrete example would go as follows:

1. The [DAGRIS](https://github.com/ilri/DAGRIS) project central repository is already created on GitHub.
2. Clone that, `git clone git@github.com:ilri/DAGRIS.git` to your local machine.
3. Create a feature branch more specifically a [task](https://github.com/ilri/DAGRIS/wiki/Workflow#task) branch, `git checkout -b task-231-feature-to-implement`. You can also just name your branch as `task-231` for the sake of brevity. 
4. Once a meaningful amount of work is done, usually at the end of each day, the developer commits his/her changes to the task branch, 
  
  `git commit -am "Message of what has been done. #231". 

   `#231` is a reference to the task.

5. After one or more several commits if the feature described under the task is done, then the developer makes the last commit of the task, with appropriate message to auto close/fix the task.

  `git commit -am "Message of what has been done. closes #231".

5.  When the developer finishes up work a feature, he/she merges the feature branch to the master branch:
(after making the last push to the feature branch on the remote)

`git checkout master`

This would switch to the master branch also moving the file system to the state the master branch is in, then the developer needs to do a pull request:

`git pull`

Then would merge the branch to the master as follows:

`git merge task-231-feature-to-implement`

This will merge all the changes from the `task-231-feature-to-implement` branch into the master one. Then this would be pushed to the master branch:(It might be a good idea to do a pull first.)

`git push origin master`


# GitHub Scrum
This  section describes an adaptation of Scrum to GitHub. The main idea behind this approach is that by creating three new issue types; Project Backlog Items, Sprint Backlog Items and Tasks, we would be able to maintain a list for each new issue type.

## Project Backlog
A list Project Backlog Items would comprise the Project Backlog. This list contains the main features to be implemented on a granular level. This list is more or less already defined in the **Objectives** section of DAGRIS Drupal Porting Project Terms of Reference.

## Sprints
Sprints will be represented as [milestones](https://github.com/ilri/DAGRIS/issues/milestones) in GitHub. Each Task will be defined under a milestone, i.e. a task is otherwise know as a Sprint Backlog Item. 

## Tasks
A task is the smallest element of work, usually to be completed within a day. A task is the same thing as a Sprint Backlog Item as each task is defined within a Sprint. One or more tasks would define to a single Sprint. Tasks are referenced in each git commit message so as to related work done at any given time to a task assigned to the developer.

## Associate Commits with Tasks
To associate tasks with commits, include the issue reference number in your commit message as follow:

`git commit -am "Implement the multiple domain support #35"` The `#35` is reference to the issue number.

## Closing Issues via Commit Messages

In order to close an issue via a commit message you can a key word before the issue reference in your commit message as follow:

`git commit -am "Implement the multiple domain support closes #35"` you can also use the `fixes` keyword when the task is related to a bug. This automatic closing/fixing happens only when the commit is merged to the main branch, that is in our case only when commits find their way in our `master` branch.