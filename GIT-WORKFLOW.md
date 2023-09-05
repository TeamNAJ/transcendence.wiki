# Enable local config  
Make sure to enable local configuration with the following commands  
``git config core.hooksPath .githooks``  
``git config user.email youremail@domain.ext``  
``git config user.name yourname``  

# Commit syntax  
Here is the commit norm we will follow for this project, the commit message is composed of a title line and a body.


**The title MUST respects this format:**  
`TAG` `TITLE` (`SCOPE`):  

The `TAG` can be one of the following only:  
`DOC` : the commit is adding documentation, no code is involved.  
`ADD` : adding a new feature, a new file of importance.  
`UPDATE` : Updating an existing code/feature.  
`WIP` : this is a work in progress, this is not allowed on master.  
`MERGE` : Mandatory for a pull request.  
`FIX` : self explanatory, this fixes an issue (make sure to include Close# to linked issues).  
`REWORK` : rewriting the code to make it cleaner, this is not supposed to change the way it behaves.  

The `TITLE` must be short and explicit.  
`SCOPE` is optional, a typical use would be to explicit the scope where this belongs like (`BACKEND`) (`CHAT`) (`GAME`) etc.  
The `TITLE` MUST end with `:` to explicit the end of the title  

**The `body` MUST  be composed as such:**  
`an empty line after the title`  
Multi-line description of the content of the commit.  
Try to keep the description result oriented not issue oriented.  
Possible `close #` for commits that solve issues.

Good practices also include not over-using the `git add .` and `git add *` (prefer `git add -u` and manual addition of new files)  
Never use `git commit -m` use `git commit` instead and take the time to write decent messages.  

# Commit frequency  
You SHOULD commit regularly, small commits make good commits.  
If your commit is 100+ lines modified, it's likely you should have split it in several small commits.  
The idea behind this is that if you split in several small commits and one of them includes an error you can `git revert` it easily.  

# Commit content  
You MUST NOT commit broken code.  
At the exception of the `WIP` tag, only allowed on initials-prefixed branches and removed from the other branches.  
The use of `WIP` MUST stay an exception and MUST NOT become a habit.  


# Pull request frequency  
Do not wait too long before making a pull request.  
The way the workflow is built induces a need to regular merge of code.  
An automation of tests will be built and added to the project (CI) therefore the sooner your merge your code, the sooner the unexpected behaviour or straight errors in your code will be noticed.  


# A workflow example with commands  
go on github and add the issue I'm working on to "work in progress" with me as contributor  
`git checkout master`  
`git checkout -b aw/nameofthefeatureIwillbeworkingon`  
> *coding phase including several commits*  
>     `git add myfile` (please also use `git status` `git add -p` or `git add -e`)  
>     `git commit`  

`git checkout master`  
`git pull`  
`git checkout aw/nameofthefeatureIwillbeworkingon`  
`git rebase master`  
`git push -f`  
go on github and create a pull request  