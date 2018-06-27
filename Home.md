# Script to auto merge develop/feature branch with master
## STEPS
```
1: Create automerge.sh file on your system
```
```
2: Add All RepoPaths of your repo's
```
```
3: Change github username and password
```
```
4: Change master branch name
```
```
5: Run ./automerge.sh
```

## automerge.sh 

```
#!/bin/bash
# declare an array called files, that contains 3 values
#!/usr/bin/expect -f

declare -a RepoPaths=(
    "/var/www/html/educomp/kapil/git-test"
#    "/var/www/html/educomp/kapil/git-test"
)
MASTER_BRANCH='master'
GIT_USER="<username>"
GIT_PASS="<password>"

#Loop
for REPO in "${RepoPaths[@]}"
do
  echo "INIT MERGE STEPS FOR REPO: $Path"
  cd $REPO
  URL=$(git remote -v | head -n1 | cut -f2 | cut -d" " -f1)
  CURRENT_BRANCH=$(git rev-parse --abbrev-ref HEAD)

  if [ "$MASTER_BRANCH" == "$CURRENT_BRANCH" ]; then
    echo "ALREADY ON MASTER BRANCH"
  else 
    LAST_COMMIiT=$(git rev-list -1 HEAD)
    PUSH_URL="https://$GIT_USER:$GIT_PASS@${URL:8}"
    echo "PUSH URL = " $PUSH_URL " AND CURRENT BRANCH = " . $CURRENT_BRANCH
    echo Automatically merging commit $LAST_COMMIT from $CURRENT_BRANCH rippling to $MASTER_BRANCH
    echo CHECKOUT BRANCH $MASTER_BRANCH
    git pull $PUSH_URL $CURRENT_BRANCH
    git checkout $MASTER_BRANCH 
    echo TAKE PULL OR $MASTER_BRANCH
    git pull $PUSH_URL $MASTER_BRANCH
    echo GO BACK TO CURRECT BRANCH $CURRENT_BRANCH
    git checkout $CURRENT_BRANCH
    echo MERGE $MASTER_BRANCH INTO $CURRENT_BRANCH
    git merge $MASTER_BRANCH
    echo PUSH MERGE CHANGES TO $CURRENT_BRANCH
    git push $PUSH_URL $CURRENT_BRANCH
  fi
done
```



# Output
```
root@ITPL-LPTP-038:/var/www/html/educomp/kapil# ./auto-merge.sh 
INIT MERGE STEPS FOR REPO: 
PUSH URL =  https://<username>:<password>@github.com/kapil019/git-test  AND CURRENT BRANCH =  . develop
Automatically merging commit from develop rippling to master
CHECKOUT BRANCH master
From https://github.com/kapil019/git-test
 * branch            develop    -> FETCH_HEAD
Already up-to-date.
Switched to branch 'master'
Your branch is up-to-date with 'origin/master'.
TAKE PULL OR master
remote: Counting objects: 3, done.
remote: Compressing objects: 100% (3/3), done.
remote: Total 3 (delta 1), reused 0 (delta 0), pack-reused 0
Unpacking objects: 100% (3/3), done.
From https://github.com/kapil019/git-test
 * branch            master     -> FETCH_HEAD
Updating 1995b8a..06c2d5d
Fast-forward
 README.md | 2 ++
 1 file changed, 2 insertions(+)
GO BACK TO CURRECT BRANCH develop
Switched to branch 'develop'
Your branch is ahead of 'origin/develop' by 5 commits.
  (use "git push" to publish your local commits)
MERGE master INTO develop
Updating 1995b8a..06c2d5d
Fast-forward
 README.md | 2 ++
 1 file changed, 2 insertions(+)
PUSH MERGE CHANGES TO develop
Total 0 (delta 0), reused 0 (delta 0)
remote: This repository moved. Please use the new location:
remote:   https://github.com/kapil019/git-automerge.git
To https://<username>:<password>@github.com/kapil019/git-test
   1995b8a..06c2d5d  develop -> develop
```
