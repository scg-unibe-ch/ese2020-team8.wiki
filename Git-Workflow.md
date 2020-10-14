# Git Workflow

## The Principle

“Master” is always ready to be released on LIVE, with everything fully tested and approved (production-ready). In our case the master branch is the one to submit our deliverables.

“Develop” is the branch to which all feature branches are merged and where all tests are performed. Only when everything’s been thoroughly checked and fixed it can be merged to the Master.

![image](gitflow.png){width=500px}

For developing a new feater create a new branch. After finishing the feature create a pull request. The pull request got supervised and included into the development branch. We collect all features in our development branch, before we update our master branch to the new "base" level. It's important to pull the master branch before starting developing a new feature.

## Command Collection

### initialize git
```
git init
```

Solution in case of the following error:
> fatal: not a git repository (or any of the parent directories): .git

### current branch
```
git fetch  
git fetch origin  
git fetch <remote> <branch>
git checkout -b <branchname>
```
The git fetch command downloads commits, files, and refs from a remote repository into your local repo. Fetching is what you do when you want to see what everybody else has been working on.  
git fetch can fetch from either a single named repository or URL, or from several repositories at once if <group> is given and there is a remotes.\<group\> entry in the configuration file.


### working copy
```
git status
git add .
git add <path/filename>
git diff
git diff -staged
git diff [first branch] [second branch]
```


## Workflow
1. Check what you collegues worked on: `git fetch`
2. Get the changes in you local repo: `git pull`
3. Create new branch for developing feature: `git checkout -b`
4. Add created files: `git add <filename>`
5. Commit work regularly: `git commit -m "<comment>"`
6. Finally push your commits to your branch: `git push`
7. Pull request 
   
