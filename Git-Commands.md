# Git commands #

## Updating a branch ##

Always, before to start a project, update the **develop branch**:

```
#!git

git pull origin develop
```

## Creating new branches ##

You need to create branches from develop branch, for example **dashboard branch**:


```
#!git

git checkout -b dashboard
```

## Pushing changes into the branch ##

To push the current changes (development) into the branch, for example **dashboard branch**:


```
#!git

git add -A

git commit -m "commit message"

git push origin dashboard
```


## Merging branches into develop branch ##

After to finish the current development, is necessary to merge it into **develop branch**:


```
#!git

git checkout develop

git merge --no-ff dashboard
```