# Understand Git branch , pull/merge request :     

##  What is Git Branch ? 
 
* A Git branch is like a separate path of development in our project. 
* It's a way to work on different features, fixes, or experiments without affecting the main codebase. 
* Let's Imagine a tree trunk representing in our main project, and branches are like new shoots growing off that trunk. So we can work on these shoots 
  separately, then merge them back into the main trunk when they're ready. Branches help us to organize our work and collaborate with others effectively 
  in git.

## What is Checkout Code? 

* "Checking out code" is a term used in version control systems like Git.  
* In simple words, it means that you're getting a copy of the code from a repository onto your local computer.
* Let’s consider an example of  borrowing a book from a library : 
            we take a copy of the book home to work with, but the original stays in the library for others to access.When you "check out" code in Git, 
     you're essentially downloading a version of the code onto your computer. You can then make changes, experiment, or work on new features without 
     affecting the original code that others might be working on.
* After making changes, you can choose to save and share those changes with others by committing them back to the repository.   


##  Pull Request and Merge in Git : 

### Pull Request  -
         
* A pull request is a request you make to the maintainers of a project to "pull" your changes into the main codebase.
* It's like saying, "Hey, I've made some changes or additions to the code, and I'd like you to take a look and consider adding them to the main project."


### Merge in git -


* Merging is the action of combining the changes from one branch (usually a feature branch or a pull request) into another branch, typically the main 
   branch (like master or main).
* When a pull request is approved and ready to be included in the main codebase, the changes are merged into the main branch.
* It's like taking the changes you've made in your own branch and integrating them into the main codebase so that everyone who uses the project can 
  benefit from your work.


> Merging code in Git involves combining changes from one branch into another. Here's a simple overview of how to do it:


1. Checkout the Target Branch :
      First, switch to the branch where you want to merge changes. Typically, this is the branch you want to merge changes into, like the main branch 
  (master or main).

   ex: git checkout <target_branch>

1. Merge the Source Branch :
        Once you're on the target branch, use the git merge command followed by the name of the branch you want to merge into the current branch. This is 
   usually the branch where you made your changes, like a feature branch.
  
   ex: git merge <source_branch>

1. Resolve Conflicts (if any) : 
        If Git encounters any conflicts during the merge process, you'll need to resolve them manually. Git will mark the conflicted areas in your files, 
   and you'll need to edit them to resolve the conflicts

1. Commit the Merge : 
        After resolving any conflicts, stage the changes and commit the merge.
        
        ex: git add .
            git commit -m "Merge changes from <source_branch> into <target_branch>"

1. Push the Merged Code :
        Finally, if you want to share the merged changes with others, push the changes to the remote repository.

        ex: git push origin <target_branch>

      