### Branching Basics
- git lol --> notice that HEAD currently points to master branch.[(HEAD -> master, origin/master) ]
- git branch testing --> create a new branch called testing, currently this branch is only on your local. This command has only created the branch and not switched the branch, you should still be on master branch.[(HEAD -> master, origin/master, testing)]
- git checkout testing --> switch to the testing branch. Notice that the HEAD pointer has now moved to the testing branch. [(HEAD -> testing, origin/master, master)]
- git checkout -b <branch name> --> a shortcut that combines the above two branches.
- vim test.rb --> create a new file and add text to it.
- git status
- git add test.rb
- git status
- git commit -m 'first commit to testing branch'
- git lol --> The testing branch has moved forward, but your master branch still points to the commit you were on when you ran git checkout to switch branches. [(HEAD -> testing)]
- git checkout master
- git lol --> Notice that the HEAD pointer has now moved back to master [(HEAD -> master, origin/master)]
- ls --> you will see the new file that you had created in the testing branch is missing, this is because git reverted the files in your working directory back to the snapshot that master points to.
- git checkout testing
- vim file2 --> edit an exiting file.
- git commit -a -m "made changes to file2 in testing branch"
- git lol
- git checkout master
- vim file2 --> edit the same file we made changes to in the testing branch.
- git commit -a -m "made changes to file2 in master branch"
- git lol

_Take a pause at this moment to look closely at the lol result. You will see that your two branches, testing and master have now diverged._

### Branching and Merging
- git co -b Newbranch1 --> Create a new branch and check it out.
- git lol --> (HEAD -> Newbranch1, master)
- git branch --> tells you all the branches you have and the branch you currently are on.
- vim file1 --> edit an existing file.
- git commit -a -m "added text to file2, under NewBranch1"
- git lol --> [(HEAD -> Newbranch1)]
- git co master
- git co -b hotfix --> Created a new branch hotfix and switched to it.
- git lol --> (HEAD -> hotfix, master)
- vim file1 --> Edit the same file. Make sure the edit in two branches[Newbranch1 and hotfix] are in different lines.
- git lol --> (HEAD -> hotfix) Indicating that now hotfix is ahead of master.
- git co master
- git merge hotfix --> The changes made in hotfix are now merged automatically in the master branch.
- git lol --> (HEAD -> master, hotfix) Indicating that both master and hotfix are at the same point.
- git branch -d hotfix --> delete the hotfix branch.
- git co Newbranch1
- vim file1 --> make more changes to the same file, but make sure it is in different lines.
- git lol --> [(HEAD -> Newbranch1)], notice that the Newbranch1 is ahead of master by 2 commits and it shows master has additional changes that the Newbranch1 does not have, this is shown by the divergence of the new branch.
- 