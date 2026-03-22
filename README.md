# WEEK-2-GIT-AND-VERSION-CONTROL-


##  Explain Version Control


**Version control** is a system that records changes to a file or set of files over time, so that one can recall specific versions later, collaborate with others and manage code efficiently.

**Version control** allows you to revert selected files back to a previous state, revert the entire project back to a previous state, compare changes over time, see who last modified something that might be causing a problem, who introduced an issue and when, and more. Using a **Version control** also generally means that if you make mistakes or lose files, you can easily recover. 




## Explain Difference Between Git and GitHub


**Git** is an open-source version control system used for managing and tracking changes in code. **Git** is downloaded and installed on your computer, therefore it is used offline.

                       ***while***

**GitHub** is a code hosting website that stores Git projects and allows collaboration. **Github** works as an online software.




##  List 3 Other GitHub Alternatives


Some GitHub alternatives include:

* GitLab
* Bitbucket
* Gitea




##  Difference Between Git Fetch and Git Pull


| Git Fetch | Git Pull |
|-------------|------------|
| Gets the latest changes from the remote repository. | Gets the latest changes and immediately applies (merges) them into your current branch. |
| Safer because it lets you check the changes before merging. | Faster to use, but can sometimes lead to merge conflicts. | 

 


##  Explain Git Rebase


**Git rebase** moves or reapplies a series of commits made on one branch (for example, develop) onto the top of another branch (for example, master).


### Command for Git Rebase:


**git rebase** (--continue|--skip|--abort|--quit|--edit-todo|--show-current-patch).





##  Explain Git Cherry-pick


**Git Cherry-pick** allows you to copy a specific commit from one branch and apply it to another branch.


### Command for Git Cherry-pick:

**git cherry-pick** (--continue | --skip | --abort | --quit).