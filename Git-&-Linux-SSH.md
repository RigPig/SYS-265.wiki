Version control systems like Git are indispensable tools in modern IT environments. They allow for the efficient management of configurations, source code, and scripts, ensuring traceability and collaboration among team members.
### Git
- Git is installed on the Docker01 server to enable version control functionalities.
- I cloned my private Git repository to Docker01 using the git clone command.
- Create Directory Structure: Organize the local repository to accommodate configuration files and scripts effectively.
- Add, Commit, and Push: Configuration files are added, committed, and pushed to the GitHub repository for version control and collaboration.
- Git Bash software downloaded on mgmt01 to enable git functionality on windows
***
### Hardening SSH
- I cloned my tech journal repository to Web01
- An RSA key pair is generated on Web01, and the public key is added to the local repository.
- RSA key modifications are committed and pushed to the GitHub repository.
- A script named secure-ssh.sh is created to automate the process of creating a passwordless user for SSH login using RSA key pairs.
The script ensures that root login is disabled for enhanced security.

***
### Command Rundowns
git config --global user.name "": Specifies your identity to Git.

git config --global user.email <email>: Specifies your email address to Git.

git clone <repo>: Duplicates a repository to your local machine. Example: git clone https://github.com/drewwbikk/SYS265.

git add: Includes a file or directory for the next commit. You can add directories using '.', individual files using their filenames, or all files in the repository using '*'.

git commit: Records changes to the repository, preparing them for upload but does not upload them immediately. Example: git commit -m "commit message".

git push: Uploads changes from your local repository to the remote repository.

git status: Displays the status of files in your repository, indicating which ones have been modified and which ones need to be committed.

git pull: Retrieves and merges changes from the remote repository into your local working directory.
