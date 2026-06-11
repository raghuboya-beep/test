# Git Training
Git Learning comprises in this project 
-> Creating Branches
-> Switching Branches
-> Merging Branches
-> Resolve Merge Conflicts
-> Adding to Staging Area
-> Committing with message
-> Setup connection with GitHub
-> Tested the connection

Commands Used:
git init -> Initialized the git folder
git status -> Status of git which shows(Untracked files and Modified files or Nothing to commit)
git add <filename> -> Add to staging area from working directory(Local)
git commit -m <Commit message for reference>
git switch <switching-branch-name> -> Switch from current branch to destination branch
git switch -c <create-and-switching-branch-name> -> Create the branch and switched to it from current branch
git log -> Shows history of commits in your repo
git log --oneline -> Provides compacts version of above
git branch -> List the branches and * refers current branch
git merge <merging-branch> -> Merge branch from current to merging-branch
eval $(ssh-agent -s) -> Start the SSH agent and configure the current shell to use it
ssh-add ~/.ssh/id_ed25519 -> Added private key into the local SSH agent
ssh-add -l -> lists the identities (SSH keys) currently loaded into the SSH agent
ssh -T git@github.com -> Test the connection added private key and public key from Github account
git remote -v -> List the remote connections
git remote add <nick-name> <repo-URL> -> Add the repo to where push and pull code
these developer changes
