# Create a Git Repository on GitHub "GitTinkerToys".

### Create the repository and connect it to remote. [First Commit]

- mkdir GitTinkerToys --> Make an empty directory
- cd GitTinkerToys --> Change the directory
- echo "# GitTinkerToys" >> README.md --> Write a README.md file
- git init --> Initialize the repository as a git repository
- ls -a --> should show you a hidden directory .git, this directory is where git stored all the information.
- git add README.md --> Add README.md to git staging area.
- git commit -m "first commit" --> Tagging everything staging area  with a message.
- git remote add origin https://github.com/abhishekkhare/GitTinkerToys.git --> attaching the local repository to remote.
- git push -u origin master --> Pushing everything committed till now to the remote repository.



