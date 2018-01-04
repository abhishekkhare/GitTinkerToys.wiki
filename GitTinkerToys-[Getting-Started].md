### Help
- git <verb> --help
- git commit --help
- git status --help
- git push --help

### Create the repository and connect it to remote. [First Commit]
- Create a Git Repository on GitHub "GitTinkerToys".
- mkdir GitTinkerToys --> Make an empty directory
- cd GitTinkerToys --> Change the directory
- echo "# GitTinkerToys" >> README.md --> Write a README.md file
- git init --> Initialize the repository as a git repository
- ls -a --> should show you a hidden directory .git, this directory is where git stored all the information.
- git add README.md --> Add README.md to git staging area.
- git commit -m "first commit" --> Tagging everything staging area  with a message.
- git remote add origin https://github.com/abhishekkhare/GitTinkerToys.git --> attaching the local repository to remote.
- git push -u origin master --> Pushing everything committed till now to the remote repository.

### Git Setup and Short Cuts
- git --version --> Provides information about the current version of git.
- git config --global user.name "Abhishek Khare" --> Sets up your name in git.
- git config --global user.email "abhishek.khare@anymail.com" --> Set up your email in git.
- git config --global alias.ff "log --format=fuller" --> Sets up `git ff` as a alias for `git log --format=fuller`
- git config --global alias.lol "log --pretty=oneline --abbrev-commit --graph --decorate --all --date-order" 
- git config --global alias.lola "log --pretty=oneline --abbrev-commit --graph --decorate --all"
- git config --list --> lists all the configuration setup.

### Steps to add a files  to master branch
- vim foo --> add a new file 'foo' to your directory with some text.
- git status --> List which files are staged, unstaged, and untracked. Currently we have only one unstaged file foo.
- git add foo --> Stage all changes in <file> for the next commit.
- git commit -m "Adding foo for the first time" --> Record changes to the repository along with the message.
- git push --> push the current committed changes to the remote repository.

**Note:** Your changes in the "foo" file are now available in the remote repository.

### Steps to transfer only a few changes to remote.
- vim foo --> add text in new line to foo file.git 
- vim bar --> add a new file 'bar' to your directory with some text.
- git status --> tells us that we have one modified file 'foo' and one untracked file 'bar'.
- git add bar --> adding file "bar" to the staging area.
- git commit -m "Adding bar for the first time"
- git push 

**Note:** Your changes in "bar" file are now available in the remote, however the changes in "foo" are not available in remote. This is because the changed in foo were never added to the staging area.

- git add foo
- git commit -m "changes were made to foo for 2nd time"