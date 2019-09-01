### Check if current directory is a Git repository
`git rev-parse --is-inside-work-tree`
### How can I determine the URL that a local Git repository was originally cloned from?
`git config --get remote.origin.url`
### If you require full output and you are on a network that can reach the remote repo where the origin resides
`git remote show origin`