# Git Versioning System
![image](https://user-images.githubusercontent.com/60520606/159121631-9fe3ddca-1d78-4fba-b3b1-e4844736ee07.png)

## Useful Resources:

* [Git For Ages 4 And Up](https://www.youtube.com/watch?v=1ffBJ4sVUb4)

* [Git Cheat Sheet](https://education.github.com/git-cheat-sheet-education.pdf)

* [Intro to Github](https://ourcodingclub.github.io/tutorials/git/)

* [Git Documentation: Getting Started](https://git-scm.com/book/en/v2/Getting-Started-About-Version-Control)

* [Git — Version Control System](https://towardsdatascience.com/git-version-control-system-666a1ffd85d3)

## Introduction to Git 

Version control is used to keep track of changes and retrieve them later. People control files in real life and occasionally duplicate them by transferring them to a different folder only to acquire a versioning procedure. VCS was established for the software development cycle to make it easier to check the versions. Working with several persons and having multiple versions on the system is possible with centralized version control systems. Because this sort of system has several flaws that prevent collaborators from adding new versions, Distributed Version Control Systems (DVCS) were developed. Git is an example of a distributed version control system (DVCS). It allows you to view all of your history. The cloning option also copies all of your history.

## Introduction to Github 

* On the repositories page, select the New button to establish a new repository.
* You may make a name public or private once you've given it.
* You can provide some project information by including a readme file. On the other hand, adding a gitignore file prevents you from sharing superfluous files. Depending on your development language, you can choose a template for the gitignore file.
* You can commit your files after making certain modifications.
* In your repository, you may make new folders and files. It's your area to alter as you choose.
* You may utilize the clone option to copy the repository folder to your own machine.
* The commands on the terminal can be used to control the repository.

## Useful Git commands

### SETUP

Configuring user information used across all local repositories

* `git config --global user.name “[firstname lastname]”` >>> set a name that is identifiable for credit when review version history

* `git config --global user.email “[valid-email]”` >>> set an email address that will be associated with each history marker

* `git config --global color.ui auto` >>> set automatic command line coloring for Git for easy reviewing

### SETUP & INIT
Configuring user information, initializing and cloning repositories

* `git init`>>>
initialize an existing directory as a Git repository; starts a repository (initializes empty Git repository in the directory)


* `git clone [url]`>>>
retrieve an entire repository from a hosted location via URL

### STAGE & SNAPSHOT
Working with snapshots and the Git staging area

* `git status`>>>
show modified files in working directory, staged for your next commit

* `git add [file]`>>>
add a file as it looks now to your next commit (stage)

* `git reset [file]`>>>
unstage a file while retaining the changes in working directory

* `git diff`>>>
diff of what is changed but not staged

* `git diff --staged`>>>
diff of what is staged but not yet committed

* `git commit -m “[descriptive message]”`>>>
commit your staged content as a new commit snapshot

### BRANCH & MERGE

Isolating work in branches, changing context, and integrating changes

* `git branch`>>>
list your branches. a * will appear next to the currently active branch

* `git branch [branch-name]`>>>
create a new branch at the current commit

* `git checkout`>>>
switch to another branch and check it out into your working directory

* `git merge [branch]`>>>
merge the specified branch’s history into the current one

* `git log`>>>
show all commits in the current branch’s history
### INSPECT & COMPARE
Examining logs, diffs and object information

* `git log`>>>
show the commit history for the currently active branch

* `git log branchB..branchA`>>>
show the commits on branchA that are not on branchB

* `git log --follow [file]`>>>
show the commits that changed file, even across renames

* `git diff branchB...branchA`>>>
show the diff of what is in branchA that is not in branchB

* `git show [SHA]`>>>
show any object in Git in human-readable format

### SHARE & UPDATE

Retrieving updates from another repository and updating local repos

* `git remote add [alias] [url]`>>>
add a git URL as an alias

* `git fetch [alias]`>>>
fetch down all the branches from that Git remote

* `git merge [alias]/[branch]`>>>
merge a remote branch into your current branch to bring it up to date

* `git push [alias] [branch]`>>>
Transmit local branch commits to the remote repository branch

* `git pull`>>>
fetch and merge any commits from the tracking remote branch
