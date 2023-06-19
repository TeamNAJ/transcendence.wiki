Here is the commit norm we will follow for this project, the commit message is composed of a title line and a body.

**The title MUST respects this format:**  
`TAG` `TITLE` (`SCOPE`):  
`TAG` can be one of the following only:  
`DOC` : the commit is adding documentation, no code is involved.  
`ADD` : adding a new feature, a new file of importance.  
`UPDATE` : Updating an existing code/feature.  
`WIP` : this is a work in progress, this is not allowed on master.  
`MERGE` : Mandatory for a pull request.  
`FIX` : self explanatory, this fixes an issue (make sure to include Close# to linked issues).  
`REWORK` : rewriting the code to make it cleaner, this is not supposed to change the way it behaves.  
`TITLE` must be short and explicit.  
`SCOPE` is optional, a typical use would be to explicit the scope where this belongs like (`BACKEND`) (`CHAT`) (`GAME`) etc.  
The `TITLE` MUST end with `:` to explicit the end of the title  

**The `body` MUST  be composed as such:**  
`an empty line after the title`  
Multi-line description of the content of the commit.  
Try to keep the description result oriented not issue oriented.  
Possible `close #` for commits that solve issues.

Good practices also include not over-using the `git add .` and `git add *` (prefer `git add -u` and manual addition of new files)  
Never use `git commit -m` use `git commit` instead and take the time to write decent messages.  