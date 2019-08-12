# Origin / Remote vs Local
Quick definition: Origin or Remote refers to the repository kept in Git (in this case, GitHub). Local refers to the local copy of a repository on your machine.

Any changes you make to a structure, adding / modifying / removing, when performed in the local clone is- obviously- kept locally. Nothing is automatically changed in the Remote repository. That means you're safe to do _anything_ you want to your local repo. But nothing will change for other team members until your changes are `pushed` to the remote repository and subsequently `pulled` or `merged` by other team members.

# Branches
It's important that on multi-person projects, that people stay out of each other's way. Git is a tool designed to help teams do just that, while collaborating together.

Branches are the main method of keeping things organized. The basic structure is akin to a folder structure in a file system. The top level is the repository itself. Below that, it's typical to find build related structures. As an example, it's common for projects to contain;
* `origin/master`
* `origin/releases/*`
* `origin/bugs/*`
* `origin/feature/*`
* `origin/<user>/*

Branches are easy to manage either remotely or in your local repository. In Github, you can create your own branch from the `Branch: <branch>` dropdown on the `Code` tab above. The search field works as a create field as well. simply type in the name of the branch you want and if it doesn't exist, you will be presented with the option to create one from the currently selected branch.

Branches, like trees, can come from any other branch as their base. Essentially, you create a copy of the source branch so you can freely make changes that later can be merged back into the root branch. It's important to keep changes focused in the context of what's being worked on.

# Staging, Commiting, and Pushing

In your locally cloned branch, you will make changes that need to be pushed to the remote. You can easily do this from the command line using Git.

## Stage changes
To stage all your changes, open a command window to the location of your local repo. Run the command `git add --all` to add unstaged changes to the staging area.

## Commit staged changes
To commit, you need to add a description of your staged changes so they can tracked more easily by others. To do so, run the command `git commit -m "insert message between quotes"`

## Push changes
Now you're ready to push your changes to the remote repository. Simply run the command `git push`.

And that's it! Remember to keep organized and keep your commits small in scope so they are more easily tracked by your fellow team members.

# Merging
More on this in the future...