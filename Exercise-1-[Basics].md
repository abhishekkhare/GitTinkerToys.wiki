- git clone -> get the remote directory. **Checkout Repository**
- git status ->  nothing to commit, working tree clean.
- touch file1 -> new file created[the file is currently just in the working directory, not tracked by git].
- git status -> Untracked files: file1.
- vim file1 -> new file edited.
- git status -> Untracked files: file1.
- git add file1 -> file is now tracked and staged to be committed[it is now in the staging area]. **Tracking a new File**
- git status -> Changes to be committed: file1.
- vim README.md  -> change an exiting file.
- git status -> Changes to be committed: file1[new file] | Changes not staged for commit: README.md[modified].
- git add README.md -> add this modifeid not staged file for next commit. **Staging Modified Files**
- git status -> Changes to be committed:file1[new file] README.md[modified]
- vim README.md -> changing a file that is currently being tracked by git. 
- git status -> Changes to be committed:file1[new file] README.md[modified] | Changes not staged for commit: README.md[modified]. **Viewing Staged and Unstaged Files**

**Note** - is listed as both staged and unstaged. How is that possible? It turns out that Git stages a file exactly as it is when you run the git add command. If you commit now, the version of README.md as it was when you last ran the git add command is how it will go into the commit, not the version of the file as it looks in your working directory when you run git commit. If you modify a file after you run git add, you have to run git add again to stage the latest version of the file.

- git commit --> Commits changes to the local repository. This includes all the changes in the staging area, it does not include any change done after the git add command. **Committing Changes to local repository**
- git status --> Changes not staged for commit: README.md
- rm index.html --> remove an existing file.
- git status --> Changes not staged for commit:index.html[deleted].
- git rm index.html --> the file is staged for removal and will be removed in the next commit. **Removing Files**
- git commit -m "removed index.html chap2-3"
- git status --> nothing to commit, working tree clean
- git mv bar bar1 --> renaming an existing file. **Moving Files**
- git status --> Changes to be committed:bar -> bar1[renamed].
- git log --pretty=oneline --abbrev-commit --graph --decorate --all --date-order --> See your changes in tree  **Viewing the commit history - Shortcut from .gitconfig will be git lol.**

- touch file2 
- vim file2
- git status
- git add file2 
- git status
- git commit -m "adding file2 for chap2-5"
- git lol
- touch file3
- vim file3
- git status
- git add file3
- git status
- git commit --amend --> **Undoing Commits**

**This command takes your staging area and uses it for the commit.The same commit-message editor fires up, but it already contains the message of your previous commit. You can edit the message the same as always, but it overwrites your previous commit. You end up with a single commit – the second commit replaces the results of
the first.**
- git lol --> notice that the tree has not changed.
- 
