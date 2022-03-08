remote branch name: dylan, origin

### local branch list
- git branch

### local branch 삭제
- git branch -d <branch_name>
- git branch -D <branch_name> (force)

----

### remote branch list
- git remote show dylan

### remote update
- git remote update dylan --prune

### remote branch 삭제
https://stackoverflow.com/questions/2003505/how-do-i-delete-a-git-branch-both-locally-and-remotely

- git push -d <remote_name> <branch_name>
- git push -d -f dylan <branch_name> (force)
