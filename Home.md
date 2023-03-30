# Welcome to git documentation

***

> git clear

Clear the git command prompt

> git log

View pass history of commmit

> git log --oneline --decorate --graph --all

Oneline, display short & concise log info. Decorate, shows the branch name if possible. Graph, show how is each branch created. All, display all logs even from other branch.

> git log "from commit id".."to commit id"

View pass history of commmit, from a commit to another  e.g. git log d110129..74d91c5

> git log --oneline

View pass history of commmit, simplified

> git log --stat

Show which file were edited and how many lines were added or removed. Press space to additional information.

> git log -p

Display the full diff of each commit. Very detail view of the project. Press space for more information.

> git log -p "insert directory name"

Display full diff of that directory commit.

> git log -oneline --grep="insert string"

Search through the entire repo and return those that contain the string

> pwd

Check current directory in the git

> git help glossary

Open up the manual page of git. Contain most git commands and its documentation

> git help "insert command"

Open up the git documentation of the specific command

***

## Setting up author / user for Git

> git config --global --list

Check for any existing user for the git

> git config --global user.name "insert name"

Add user username into Git

> git config --global user.email "insert email"

Add user email into Git

> vi ~/.gitconfig

Open up the file that shows all configured user

> :q

Hit enter to use this command to quit the open file

> :wq

Hit enter to use this command to quit & save the open file

***

## Creating repo using command line & from scratch

> mkdir "insert repo name"

Create folder

> cd "insert repo name"

Navigate into the repo folder

> ls -l

Show all directory & files 

> git init

Initialized empty git repo, e.g. after creating a folder at the desired navigation, use this command to create a repo

> ls -al

Show all directory & files including hidden

> echo "insert text you want" >> "insert file name" .txt

Create a example of text file with text inside

> cat "insert file name"

Output the content of the file

> cp "insert file path with file" .

Copy specific file into the git

> unzip "insert file path with file"

Unzip the file

> rm "insert file path with file"

Remove the file

> mv "insert folder path" "insert desire folder name"

Renaming of folder

***

## Committing changes in Git

> git status

Check for file status and what to be added for commit

> git status -s

Check for file status and what to be added for commit, short form

> git add "insert file" or . (for all files)

Add all changes to be committed

> git rm --cached "file name"

Remove added files that you don't want to commit

> git restore --staged "file name"

Unstage a tracked file

> git commit -m "Add you commit message"

Commit the file & add a message

> git commit -am "insert comment" 

Commit the file & add a message, skipping the add part command (this command include add). Take note, new file have to go through git add & git commit before using this command.

***

## Git branching

_**Why create & what is branch?**_

1. Enable parallel development
2. Keep master branch safe from questionable code
3. Branch are usually created to develop a new feature or bug fixing
4. Unstable code is never committed to main or production code base
5. New branch get it's own working directory index or staging area and commit history.
6. Branches are just pointer to commits
7. Branch are not container for commits

> git branch "insert branch name"

Create a branch from master

> git branch -a

Show all branch regardless of local or remote

> git branch -m "old branch name" "new branch name"

Change branch name

> git branch

Display list of local branches

> git branch -d "insert branch name"

Delete branch

> git branch -D "insert branch name"

Delete not fully merged branch

> git checkout "insert branch name"

Switch to another branch

> git checkout "insert commit id (get it by using git log --oneline)"

Open a read only commit of the selected, any changes will not be saved

> git checkout master

Returning to back to the master branch

> git checkout "insert commit id" "insert file name"

Revert the file to previous state and push it to the main branch (be careful)

> git checkout HEAD "insert file name"

Based on the following command above, if decided not to proceed with the file from previous commit

> git checkout -b "insert new branch" "insert existing branch as parents branch"

Create a child branch that would contain all existing commit of the parents branch

> git revert HEAD

Undo previous commit. (safe way to retrieve previous copy)

> git reset "insert file name" (optional to insert file name)

Undo changes in the staging area & working directory. Can be dangerous. Should only be used to undo local changes.

> git reset --hard

Undo changes in the staging area & working directory and revert back to the previous working commit. Removing all changes.

> git reset "insert commit id"

Undo changes in the staging area & working directory and revert back to the previous selected commit id.

> git clean

Removing untrack file. Usually use together with git reset, move back to the exact state of the previous commit.

> git clean -n

Show which file will be remove without actually removing it.

> git clean -f

Remove untracked file by force. Force is usually set to true by default. It will not remove untrack file specify by git ignore.

> git clean -f "insert directory"

Remove untracked file by force but only on the specify directory. Force is usually set to true by default. It will not remove untrack file specify by git ignore.

> git clean -df

Remove untracked file and directory by force. Force is usually set to true by default. It will not remove untrack file / directory specify by git ignore.

> git clean -xf

Remove untracked file and files that git usually ignore as mentioned by git ignore file. Force is usually set to true by default.

***

## Git Merge

_**Git merge fast-forward**_

1. Fast forward merge can only happen if there are no changes in the target branch before doing the merge.
2. Branching off is mot preserved in the commit history.

> git merge *insert branch name*

This will merge branch into master. It will display the commit id, types of merge, file modified & how many files are affected.

_**Git merge No fast-forward**_

1. Branching is preserved even after delete

> git merge *insert branch name* --no-ff

Merge branch without fast forward. Git will open default text editor. 

_**Git 3-way merge**_

1. It is use when there is not a linear path from the source branch to the master branch
2. E.g. Few branch before master, there's a few feature branch.
3. Uses dedicated commit to tie together two histories.

> git merge *insert branch name* -m "insert comment"

Git will automatically use 3 way merge

_**Git merge conflict**_

1. Happens when two branches you are trying to merge both change the same part of the same file. Git are not able to figure which file to use.
2. Git will stop the merge commit and you will have to resolve the conflicts manually.
3. Will only occur in the event of a three way merge.
4. Perform merge as usual, git will prompt merge conflict. Edit the merge conflict file.

> git mergetool

Open up an editor to resolve conflict issue.

> git config --global mergetool.keepbackup false

After resolving the merge conflict, git will auto generate a backup file. This command will disable the auto generation of this back up file. Helps to avoid creation of unnecessary backup files during generation of merge commit.

_**Cherry pick technique & why is it use**_

1. Team collaboration

Cherry picking commits from another developer's work to patch in a code module

2. Undoing changes & restoration of stale commits

Cherry picking lost commits and infusing life into stale branches

3. Bug fixes

Cherry picking bug fixes to proves quick fixes

> git cherry-pick "insert branch id"

Merge 2 different branch together.

***

## Pulling & Pushing into git

> git pull

Allows dev to sync with remote repository. Head points at current branch

> git pull origin master

Fetch commits from master branch and merges master into the branch you currently have checked out

> git push

Dev push his local changes or commits into remote repository

> git push origin master

Dev push his local changes or commits into remote repository. origin = remote repository, master = local repository

**In the event that local repository is already created and the steps to do when you create remote repository. Mainly is how to sync both repository as main branch.**

> git remote add origin https://github.com/RyanChaii/git-example.git

Add remote repository namely origin (main / master changes depends on if you wan master or main as the default branch)

> git branch -M main

Create a branch name main. -M = move (in short, this command change master to main as the default branch. This command is not require if you want default as master branch)

> git push -u origin main

-u command is usually used on the first time, to sync for both local & remote repository. This command is used to set main as the main branch.

***

## GitHub via SSH

> ssh-keygen -t rsa -b 4096 -C "key pair generation demo"

Generate SSH key for GitHub. -t = types (DSA/ RSA) -b = bits (default is 2048) -C = comments

> eval "$(ssh-agent -s)"

Enable SSH agent, start the SSH agent in the background

> ssh-add ~/.ssh/id_rsa

Add SSH key to the SSH agent (this is private key)

**Associate SSH key with GitHub account (copy public key to the repo)**

> clip < ~/.ssh/id_rsa.pub

Copy public key into the clipboard. (step 1)

Go to GitHub setting, create new SSH key & paste the copied key in (step 2 end)

> ssh -T -p 443 git@github.com

For connecting to GitHub

> git remote -v

Check if GitHub is connected through https or SSH

> git remote set-url origin git@github.com:"git hub name"/"repo name".git

Switch connection from https to SSH

> git remote set-url origin "insert https url of your repo"

Switch connection from SSH to https

> ssh-keygen -p

Enter / change password for the SSh

***

## Installing & using another text editor (subline text / can be use with notepad++ too)

1. Subline text is a powerful code editor

2. Install by visiting https://www.sublimetext.com/ & download it

3. Add programfile/sublime into the system environment

4. Open subline text in git by typing subl

5. Configure github to set sublime text as the default

> git config --global core.editor "'c:/program files/sublime text/subl.exe' -w"

6. With the newly set default editor, you no longer need to use -m when providing a git message

***

## Diff & Merge tool for Git repository

> git diff

Will display the differences of edited file in the staging area. Or after it is added to the commit area.

(Usually, tools such as visual studio code are able to display the diff)
URL: https://www.perforce.com/products/helix-core-apps/merge-diff-tool-p4merge

> git config --global diff.tool p4merge

Change default diff tool for the merge.

> git config --global difftool.p4merge.path "C:/Program Files/Perforce/p4merge.exe"

Provide the directory for the configuration

> git config --global difftool.prompt false

Switch off prompting of confirmation each time diff tool is launch

> git config --global merge.tool p4merge

> git config --global mergetool.p4merge.path "C:/Program Files/Perforce/p4merge.exe"

> git config --global mergetool.prompt false

> git config --global --list

Show that the merge and diff tool are properly configured

***

## Showing and Removing Git Remote

> git remote show origin

Display the url of the remote repository and show the tracking branch information.

> git remote remove origin

Remove the remote repository

> git remote add "insert new repo e.g. neworigin"  "insert url"

Add new remote repository name and insert URL

***

## Commit history rewriting in Git

> git commit --amend --no-edit

No edit allow making amendment without changing its commit message. E.g. you want to add files to a repo and keeps the same commit message. No new commit ID will be created since it is not push yet. NEVER AMMEND COMMIT WHEN IT HAS BEEN PUSH TO GIT REPOSITORY.

> git commit --amend

Perform similarly to command on top. However, this time, commit message are allowed to be modify.

_**What is git rebase & why is it use**_

1. Rebasing is the process of moving a branch to a new base commit.
2. E.g. [Master] C0 C1 C2 C3, at C2 its expanded to [Feature] f0, f1. Rebasing is just changing the base of feature branch from e.g. c2 to c3 instead.
3. Git process this by creating new commit and applying them to specify base.

> git rebase *insert base id* (can use master for latest branch)

This command should be generally use on a feature branch in order to change the base.

_**git rebase conflict**_

1. Use merge tool to resolve the conflict

> git rebase --continue

After resolving the conflict, use this command to continue

> git rebase --skip

For skipping this patch

> git rebase --abort

Checkout to original branch and stop rebasing

_**What is origin/master?**_

1. The local copy of the remote repository 

_**What is git fetch?**_

1. Synchronize origin master with what that is on the remote repository

2. It is possible to have more than 1 remote repository

> git fetch origin master

Perform synchronizing of origin master & remote repository