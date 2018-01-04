### Creating branches and checking them out
- git branch "feature1" --> create a new branch in our local named "feature1"
- git checkout "feature1" --> changes our current branch from master to "feature1"
- git checkout -b "feature2" --> create a new branch in our local named "feature2" and changes our current branch from "feature1" to "feature2".

### Making changes inside a branch
- git branch --> check which one is your current branch, its the one with * at the beginning.
- vim foo1 --> add a new file.
- vim foo --> change the existing file.
- git status --> modified: foo and untracked file foo1.
- git add -A --> add all the modified and untracked file to the staging area.
- git commit -m "Adding foo1 and changes to foo in feature2:branch"
- git push --> gives an error, since this branch is only in our local and remote has no knowledge of it. The latest git tells us the command to use to add the branch to remote.
- git push --set-upstream origin feature2
- git checkout feature1
- vim foo11 --> add a new file.
- vim foo --> change the existing file.
- git add -A
- git commit -m "Adding foo11 and changes to foo in feature1:branch"
- git push --set-upstream origin feature1

**Note:** Your remote now has 3 branches[master,feature1 and feature2], verify them by going to your remote repository. 



