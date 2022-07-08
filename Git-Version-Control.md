# **Git Version Control**
### Cole McAnelly | 6/1/2022 | [Guide](https://www.w3schools.com/git/default.asp?remote=github)

<!-- ----------------------------------------------------------------------------------------------------------------------------------------------------------- -->

## **Useful Links:**
 - [Guide: W3schools](https://www.w3schools.com/git/default.asp?remote=github)
 - [Guide: FreeCodeCamp](https://www.freecodecamp.org/news/learn-the-basics-of-git-in-under-10-minutes-da548267cc91/)
 - [Git Visualization Tool](https://git-school.github.io/visualizing-git/#free)
 - [Git Branching Model](https://nvie.com/posts/a-successful-git-branching-model/)
 - [GitHub Profile](https://discoverpraxis.com/10398/get-github-profile-ready-job-applications/)
   - Get your profile ready for job applications

<!-- ----------------------------------------------------------------------------------------------------------------------------------------------------------- -->
* * *

## **Table of Contents:**
 - [Useful Links](#useful-links)
 - [Uses](#uses)
 - [Terminology](#terminology)
 - [Workflow](#workflow)
 - [Staging](#staging)
 - [Committing](#committing)
 - [Branches](#branches)
 - [Stash](#stash)
 - [Undo](#undo)
 - [Remote](#remote-using-github)
 - [Contribution](#contribution)
 - [SSH](#ssh)

<!-- ----------------------------------------------------------------------------------------------------------------------------------------------------------- -->
* * *

## **Uses:**
 - Keeps a FULL history of project on local storage
 - Keeps track of changes made to code (Unknown error -> revert to stable state)
 - Develope multiple features simultaneously on seperate `branches`, without impacting each other
 - Select which version of individual peices of code you want to keep
 - Collaboration: `clone` other people's code and develope

<!-- ----------------------------------------------------------------------------------------------------------------------------------------------------------- -->
* * *

## **Terminology:**
 - **`Repository`**   = Collection of source code (aka repo)
 - **`HEAD`**         = Pointer to a branch's ***most recent*** commit.
 - **`Tracked`**      = Files that being watched for changes, ***can*** be committed
 - **`Untracked`**    = Files not being watched for changes, ***cannot*** be commited
 - **`Commited`**     = Files that ***have been*** committed to `HEAD`
 - **`Branch`**       = Separate version of the main `repository`, used for making changes
 - **`Merge`**        = Combine 2 seperate commits, all ***commit history*** will be merge into a new commit and the current branch will point to it.
   - **`Fast-Forward`** = Git forgets about merged `branch` and sees the change as a [***continuation***](https://i.stack.imgur.com/FMD5h.png) of the current one.
    Git moves the branch pointer to point at the incoming commit instead of constructing a merge commit.
 - **`Upstream`**     = Every branch has an upstream. It is that branch's ***remote location***. An upstream receives changes via push.
 - **`Downstream`**   = The "downstream" is a location that pulls code to it from an "upstream" location and makes changes.
 - **`Pull`**         = "Pull" changes from upstream location and merge with local (downstream) version.
 - **`Push`**         = "Push" changes from local downstream location to a remote upstream location.
 - **`Fork`**         = Copy of a `repository`, useful when you want to contribute to someone else's project, or make your own based on theirs.

<!-- ----------------------------------------------------------------------------------------------------------------------------------------------------------- -->
* * *

## **Workflow:**
```
      ___________________              ______________              ___________________              ______________________
      |Working Directory|              |Staging Area|              |HEAD (Local Repo)|              |MASTER (Remote Repo)|
      |:---------------:|              |:----------:|              |:---------------:|              |:------------------:|
      |    git branch   |              | git status |              |     git log     |              |                    |
      |                 |              |            |              |                 |              |                    |
      |     git add     |-->->ADD->->->| git commit |->->COMMIT->->|     git push    |-->->PUSH-->->|                    |
      |                 |              |            |              |                 |              |                    |
      |                 |<--<--<--<--<--<-- MERGE<--<--<--<--<--<--|    git merge    |<-<--FETCH<-<-|     git fetch      |
      |                 |              |            |              |                 |              |                    |
      |                 |<--<--<--<--<--<--<--<--<--<--<--PULL<--<--<--<--<--<--<--<--<--<--<--<--<-|      git pull      |
      |                 |              |            |              |                 |              |                    |
```
<!-- ----------------------------------------------------------------------------------------------------------------------------------------------------------- -->
* * *

## **Staging:**
Tell git to track changes made to specified files and stage them for `committing`.
```shell
$ git status    # Lists all changes to current branch, including tracked/untracked and staged/non-staged
$ git add -A    # Stage all new/modified/deleted files in the ENTIRE WORKING DIRECTORY
$ git add .     # Stage only new/modified/deleted files in CURRENT DIRECTORY
$ git add -u    # Stage all modified/deleted files, takes additional directory argument
```

<!-- ----------------------------------------------------------------------------------------------------------------------------------------------------------- -->
* * *

## **Committing:**
Synchronize changes that have been staged to the `HEAD`, or the branch currently checked-out.
```shell
$ git log (branch)  # Lists the branch's commit history (Default is the current branch. 'q' to quit)
$ git commit -m ""  # Commit staged files with a message ("")
$ git commit -am    # Automatically stage and commit all tracked files (Not recommended)
```

<!-- ----------------------------------------------------------------------------------------------------------------------------------------------------------- -->
* * *

## **Branches:**
Allow you to work on different parts asynchronously of a project without impacting the main branch.  
When finished, a branch's `HEAD` can be `merged` with the main project.  
Branches are ***completely independant*** of one another, each has its own staging area, `upstream`, `HEAD`, `log`, and `status`.  

Create a new branch and switch to it:
```shell
$ git branch dev        # Create a new branch called "dev"
$ git branch            # List all branches, asterisk (*) indicates current branch.
 * main
   dev
$ git checkout dev      # Check out, or move workspace to "dev" (Use '-b' to create and move to)
```
```
          o--o--D*  <-- branch-<dev> (HEAD)
         /
o--o--o-<         
         \
          o--o--M   <-- branch-<main> (HEAD)
```
After developing some features, merge it back into the main branch:
```shell
$ git checkout main     # Switch to main branch, which will receive the changes made in "dev"
$ git merge dev         # Merge changes made in "dev" to the current branch, "main" (Use --no-ff to prevent fast forward)
$ git branch -d dev     # Delete a branch called "dev"
```
```
          o--o--D   <-- branch-<dev> (HEAD)
         /       \
o--o--o-<         M*  <-- branch-<main> (HEAD)
         \       /
          o--o--o
```
Now delete the branch we don't need anymore:
```shell
$ git branch -d dev     # Delete a branch called "dev"
$ git branch            # List all branches, asterisk (*) indicates current branch.
 * main
```
```
          o--o--o
         /       \
o--o--o-<         M*  <-- branch-<main> (HEAD)
         \       /
          o--o--o
```
Notice how the changes committed in the dev branch still exist and are part of the `main` branch history.

<!-- ----------------------------------------------------------------------------------------------------------------------------------------------------------- -->
* * *

## **Stash**
Git stash is quintessential when working with multiple branches and might need to switch between the two. Stash stores the changes you have made to the working directory locally (/.git/refs/stash) and allows you to retrieve the changes when you need them. It allows you the save changes that you might need at a later stage, and is the fastest way to get your working directory clean while keeping changes intact. Use the following sequence to use `git stash`.
```shell
$ # Make changes in Branch A
$ # Save all changes in current branch <A>
$ git stash             # Stash changes [--include-untracked]
$ git checkout <B>      # Switch to Branch B
$ # Fix the bug in this branch
$ git commit -am ""     # Commit changes made
$ git checkout <A>      # Switch back to original branch
$ git stash pop         # Retrieve stashed changes
$ # Continue work on Branch A
```

Stashes are stored in a stack, and therefore have LIFO functionality, if you have multiple stashed it might be necessary to add a description when stashing changes, so when listing stashes you can differentiate them. To list stashes, use `list`, and to save stashed with a description, use `save <description>`.

```shell
$ git stash list        # List all stashes.
stash@{0}: WIP on master: d7435644 Feat: configure graphql endpoint

$ git stash save "I added a function that does something."
Saved working directory and index state On master: I added a function that does something.
$ git stash list
stash@{0}: On master: I added a function that does something.
stash@{1}: WIP on master: d7435644 Feat: configure graphql endpoint

$ git stash pop stash@{1}       # Apply and remove the changes from the stash (Default to stash[0] <- latest)
$ git stash apply stash@{1}     # Apply changes from the stash, but keep them stashed.
```


* * *
<!-- ----------------------------------------------------------------------------------------------------------------------------------------------------------- -->

## **Undo:**
If you realize you made a mistake and have already committed, dont panic, you can use git's history to restore from a commit before the mistake. You can find the commit you want by checking the log:
```shell
$ git log --oneline     # --oneline lists commits on one line each. Each line contains the commit address and message`
```

### **Revert:**
`revert` is the command to take a previous commit and add it as a new commit. (Keeping the log intact), use `--no-edit` to skip the message editor.
```shell
$ git revert (HEAD / HEAD~x) --no-edit      # x = which commit to revert (counting backwards), default = 0.
    #   2   1   0     = x                       # --no-edit skips commit message editor.
    #   O---0---O--(O)--  ==>  O---0---O---O--(0)
    #       '---------->^
```

### **Reset:**
`reset` is the command to move back to a previous commit, discarding changes logged after that commit.  
> Should avoid this method, especially if others are working with the repository.  

Even though commits no longer show up in the log, it's not removed from Git.
```shell
$ git reset dd8(commithash)                 # commithash is address of the commit  found in the log
    # |2ba|dd8|8f7|a1f|       |2ba|dd8|     # Doesn't save any changes made after resetting to that point
    #   O---0---O--(O)--  ==>  O--(0)
    #       ^<----------'
    # Args:
    #   --soft HEAD^                        # [Mode: soft]  Remove last commit | Keep in Staged | Keep progress
    #   HEAD~x                              # [Mode: mixed] Remove last commit | Remove Staged  | Keep progress
    #   --hard HEAD~1                       # [Mode: hard]  Remove last commit | Remove Staged  | Lose progess

$ git reset a1f                             # Can still reset if you remember hash (NOT IN LOG)
```

### **Amend:**
Combines changes in the staging area with the latest commit,
creating a new commit which replaces the latest commit entirely.  
Can be used to change commit messages or files (Make sure files are in the staging area first).  
> Messing with commit history is dangerous, ok to do when on your own local repo.  
> However don't change history on remote repositories, especially when others are working on them.
```shell
git commit --amend -m "message" 
```

<!-- ----------------------------------------------------------------------------------------------------------------------------------------------------------- -->
* * *

## **Remote using GitHub:**
Can be used to host code remotely for collaboration or a portfolio of projects. Can create a GitHub repository and set that repo as a remote 'upstream' of a branch in your directory. The default name of the main branch of a repo is `master`.  

You can [host your own page](https://www.w3schools.com/git/git_remote_pages.asp?remote=github) on GitHub.
| **Downstream**                   | **Upstream**                  |
|----------------------------------|-------------------------------|
| local branch: `main`, `dev`, etc | remote repo: `origin`         |
| your fork repo: `origin`         | their source repo: `upstream` |

```shell
$ git remote add name URL       # Configure a remote repo called 'name' to a given URL
$ git remote remove name        # Remove a remote upstream called 'name'
$ git remote -v                 # List any configured remotes and their URLs.
$ git fetch location            # Gets all change history of a specified remote location.
$ git diff location/branch      # Shows the differences between current branch and specified one (remote OR local).
$ git merge location/branch     # Combines the current HEAD commit with a specified one (remote OR local).
$ git pull (remote-location)    # Performs both a 'fetch' and 'merge' from the specified remote location
$ git push (remote-location)    # Pushes changes upstream, set the default with '--set-upstream upstream branch'. 
$ git branch -a                 # List ALL branches, including local and remote
$ git branch -r                 # List local branches
```

<!-- ----------------------------------------------------------------------------------------------------------------------------------------------------------- -->
* * *

## **Contribution:**
Can `fork` a repo from someone else to add that repo to my github account, then `clone` the repo to get access to the code.
```shell
$ git clone URL location            # Get access to the repo at URL, and put the code in a directory (child directory of current location).
$ git remote rename origin upstream # Rename the original origin remote, because we cannot access that repo, as it's not ours.
$ git remote add origin MYURL       # Configure a remote origin to my fork repo.
```

### **Remote Naming Conventions:**
 - `origin`       = Your main remote repository.
 - `upstream`     = Source repository.

<!-- ----------------------------------------------------------------------------------------------------------------------------------------------------------- -->
* * *

## **SSH:**
Use this [guide.](https://www.w3schools.com/git/git_security_ssh.asp?remote=github)  
Creates a pair of `keys` that sits on the physical machine, can be used for security.  
Multiple keys can be added to your GitHub account and labelled.

### **Generate SSH key and set up GitHub access:**
```shell
$ ssh-keygen -t rsa -b 4069 -C "myemail@email.com"                  # Generate public/private rsa key pair
Enter file in which to save the key (/c/Users/user/.ssh/id_rsa):    # Select a file location, or "Enter" to use default
Enter passphrase (empty for no passphrase):                         # Creates additional layer of security, even with PC access, cannot use without PW.
Enter same passphrase again:                                        # Requires password each time the SSH key is used.
ssh-add /Users/user/.ssh/id_rsa                                     # Add this SSH key pair to SSH Agent
Enter passphrase for /Users/user/.ssh/id_rsa:                       # (Using same file location from before)
Identity added: /Users/user/.ssh/id_rsa (test@w3schools.com)

$ clip < /Users/user/.ssh/id_rsa.pub                                # Copy the public key to clipboard
```

### **Add new SSH origin:**
```shell
$ git remote add ssh-origin(name) SSH(URL)
```

### **Change a remote origin from HTTPS to SSH:**
```shell
$ git remote set-url origin SSH(URL)
```