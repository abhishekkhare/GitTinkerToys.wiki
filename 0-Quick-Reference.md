**Initialization**
- git init <  project folder >

**States**
- Working - All the files and folders in your directory. These files may or may not be managed by git.
- Staging Area - Preparing the files that have been changed for final commit.
- Repository - This contains all the committed or saved changes.
- Remote - 

**Add**
- git add < filename >
- git add . —> all files in this repository.
- git add -u —> only updates
- git add -A —> all kinds of modification will be picked up
- Add moves the files from Working state to Staging state

**Commit**
- git commit -m “< Message >”
- git commit —amend
- git commit —amend —reset
- git commit -am “< Message >” —> adds the modified file to staging and then commits it.
- Moves changes from Staging to Repository stage.

**Rename**
- git mv < old filename > < new file name >
- git commit -m “< Message >”

**Delete**
- git rm < filename >
- git commit -m “< Message >”

**Show**
- git show —> shows the last commit and diff
- git show < commit ID > —> what was changed in that particular commit.

**Ignoring Files**
- ???

**Other Commands**
- git ls-files —> lists all the files that are tracked by git
- git reset HEAD < filename > —> the staged file is reset. That means it reverts the changes from staged to working.
- git checkout — < filename > —> reverts the file from repository to Working directory.

**Differences**
- git diff < pointer1 > < pointer2 >
- git difftool  < pointer1 > < pointer2 >
- git diff —> compares the current changes and the current HEAD.

**Branch**
- git checkout -b < new branch name >
- git checkout < existing branch name >
- git branch 
- git branch -d < name of the branch > --> delete the local branch.
- git branch -a --> lists all the branches


**Merge**
- Fast Forward —> 
- Automatic —>
- Manual —>
- git merge < branch name > —> Fast Forward.
- 

**Conflict Resolution**
- ????

**Tagging**
- ????

**Stashing**
- git stash 
- git stash list
- git stash pop —> git stash apply + git stash drop

**Reset** 
- git reset < commit ID > —soft —> it changes where HEAD is pointing to but no change to the index, after the command HEAD would point to the commit ID passed.
- git reset < commit ID > —mixed —> This option is the default option. It changes where HEAD is pointing to but also changes the index location. This would unstage the changes you had earlier, but they will still be available.
- git reset < commit ID > —hard —> same as —mixed, but it modifies the working directory too. Which means the changes are not only unstated, but they are removed from the working directory.

**Reflog**
- git reflog 

**Clone**
- git clone < repository >
- git clone < repository > < localFolderName >

Push
- git push —> pushes the current branch to the remote.
- git push - f —> ?????

**Fetch**
- git fetch
- git fetch -p

**Pull**
- Its a combination of Fetch and Merge.
- git pull
- git pull --all --> This will update all tracking branches.
- git pull --rebase --> does a git pull and then applies all the changes we have committed.

**Remote**
- git remote -v —>
- git remote set-url origin < new url >
- git remote show origin
- 

**Merging in local**
- git checkout master
- git pull
- git merge <branch to be merged> 
- git push 
- Delete the branch on Remote using the UI
- git branch -d <branch that has been merged>
- git fetch -p

- git checkout master
- git pull —all
- git merge <branch to be merged> 
- git push 
- git branch -d <branch that has been merged>
- git push origin :<branch that has been merged> —> The remote branch has been deleted

**Tag**
- git tag - list all the tags that you currently have.
- git tag < name of the tag > < branch name > —> simple tag
- git tag -a <name of the tag> -m “< tag message >” < commitID > —> annotated tag
- git show < tag name >
- git push origin < tag name >
- git push —tags —> push all tags
- git tag -d < tag name >
- git push origin :< tag name >
- git tag -f < tag name > < commitID >

**Rebase**

**Interactive Rebase**
- git rebase - i
- git rebase -I HEAD-<number>. —> how many commits to go back to

**Cherry Pick**
- ??????

