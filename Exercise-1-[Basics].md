- git clone -> get the remote directory.
- git status ->  nothing to commit, working tree clean.
- touch file1 -> new file created[the file is currently just in the working directory, not tracked by git].
- git status -> Untracked files: file1.
- vim file1 -> new file edited.
- git status -> Untracked files: file1.
- git add file1 -> file is now tracked and staged to be committed[it is now in the staging area].
- git status -> Changes to be committed: file1.
- vim README.md  -> change an exiting file.
- git status -> Changes to be committed: file1[new file] | Changes not staged for commit: README.md[modified].
- git add README.md -> add this modifeid not staged file for next commit.
- git status -> Changes to be committed:file1[new file] README.md[modified]
- vim README.md -> changing a file that is currently being tracked by git.
- git status -> Changes to be committed:file1[new file] README.md[modified] | Changes not staged for commit: README.md[modified].

**Note** - is listed as both staged and unstaged. How is that possible? It turns out that Git stages a file exactly as it is when you run the git add command. If you commit now, the version of README.md as it was when you last ran the git add command is how it will go into the commit, not the version of the file as it looks in your working directory when you run git commit. If you modify a file after you run git add, you have to run git add again to stage the latest version of the file.