# Git Command Cheat Sheet

A quick reference for the Git commands used in DTI412 Laboratory
Exercise 1.

## Check Git Version

``` bash
git --version
```

Purpose: Check the installed Git version.

## Configure Username

``` bash
git config --global user.name "Your Name"
```

Purpose: Set your Git username.

## Configure Email

``` bash
git config --global user.email "your@email.com"
```

Purpose: Set your Git email address.

## Display Configuration

``` bash
git config --list
```

Purpose: Display Git configuration information.

## Clone a Repository

``` bash
git clone repository-url
```

Purpose: Download a GitHub repository to your computer.

## Move into the Project Folder

``` bash
cd repository-folder
```

Purpose: Enter the local project directory.

## Check Repository Status

``` bash
git status
```

Purpose: Display the status of files in the working directory and
staging area.

## Check the Current Branch

``` bash
git branch
```

Purpose: Display local branches and identify the current branch.

## Rename the Current Branch

``` bash
git branch -m main
```

Purpose: Rename the current branch to `main` (if needed).

## Add Files

``` bash
git add .
```

Purpose: Add all modified and new files to the staging area.

To stage one specific file:

``` bash
git add filename
```

## Commit Changes

``` bash
git commit -m "Your commit message"
```

Purpose: Save staged changes in the local repository with a descriptive
message.

## View Commit History

``` bash
git log --oneline
```

Purpose: Display the project commit history in a compact format.

## Upload to GitHub

``` bash
git push origin main
```

Purpose: Upload local commits from the `main` branch to GitHub.

For a branch's first push, set its upstream:

``` bash
git push -u origin main
```

## Download Updates from GitHub

``` bash
git pull
```

Purpose: Download and integrate changes from the remote repository.

## Create a Branch

``` bash
git branch branch-name
```

Purpose: Create a new branch.

## Switch Branch

``` bash
git checkout branch-name
```

Purpose: Switch to another branch.

## Merge a Branch

``` bash
git merge branch-name
```

Purpose: Merge the named branch into the current branch.

## Delete the Old `master` Branch on GitHub

``` bash
git push origin --delete master
```

Purpose: Delete the remote `master` branch after moving to `main`, if
the old branch exists.

------------------------------------------------------------------------

## Basic GitHub Upload Workflow

Use this sequence after creating or updating files:

``` bash
git status
git add .
git commit -m "Describe your changes"
git log --oneline
git push origin main
```

For later updates, the usual sequence is:

``` bash
git status
git add .
git commit -m "Update developer profile"
git push
```