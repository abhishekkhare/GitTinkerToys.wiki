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

- 