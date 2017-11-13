remote branch name: dylan, origin

### remote 삭제
https://stackoverflow.com/questions/2003505/how-do-i-delete-a-git-branch-both-locally-and-remotely

git push -d <remote_name> <branch_name>

### remote update
git remote update dylan --prune

### remote branch list
git remote show dylan