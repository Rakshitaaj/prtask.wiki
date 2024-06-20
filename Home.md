1. Welcome to the prtask wiki✌️!

This repository is dedicated to my learning journey, focusing on using Git Bash to create pull requests (PRs).

Steps to Follow 😊
-------------------
* Download Git
* Install Git on your System
* Create a Folder
    > Right-click and select 'New Folder' or use the Git command mkdir <foldername>
* Open the Terminal in the Folder
    > If created using the mouse, open the terminal in the folder
    > If created using Git, use cd <foldername>
* Initialize Git Repository
    > Follow the command sequence in the reference image
    > After git init, create and save a text file in the folder
* Check Current Branch
    > Use git branch to see the current branch
    >  If on 'master', switch to 'main' using git branch -M main
* Commit the File
    > Stage the file using git add
    > Commit the file using git commit
    > If not logged into GitHub, configure your Git credentials:

***

          > git config --global user.email <your-github-email>
          > git config --global user.name <your-github-username>

***

* Push to Remote Repository
    > Link to remote repository using git remote add origin <remote-repo-url>
    > Push changes using git push
* Verify Changes
    > Refresh the GitHub repository page to see the created text document

***

![image](https://github.com/Rakshitaaj/prtask/assets/105485677/51874856-aebf-4c49-a1ae-30ca2639f51b)

***

* After doing the above process, In GitHub -> Settings⭐ ->Branches -> Add Branch Protection Rule -> In Repository branch patter -<branchname> and give restriction which you want. 
* After adding rule, go to the terminal and create another branch _"git checkout -b <branchname>"_ .
* To check✅, whether the branch is moved from main -> <branchname> .
* After this open the text document and edit [Note📒: The changes in one branch will not change the document in another branch].
* Using "**git status**" used to verify✅ the text document is modified or not.  
* Again, "git add" and " git commit" are  performed,then move to GitHub a pull request will be shown. 

***
 
    -- In Pull requests, create a pull request with a collaborator. The colaborator get a invitaion to their github mail
    -- Then From Reviewers the colaborator need to accept the pull request to merge our changes.
  
![image](https://github.com/Rakshitaaj/prtask/assets/105485677/eef9bdff-0cdd-4250-aa9a-b6f4f993b239)

***

* Here one can see the merged pull request done after changes done in other branch local repo to chnage it in main repository😊👍
![image](https://github.com/Rakshitaaj/prtask/assets/105485677/8e5938d1-3d4f-44af-80ed-9ddddbcb461b)

***

* To learn more view other tasks and projects.........👋👋👋

  _**GIT COMMANDS DESCRIPTION🏫**_
  -----------------------------
   - **git init** -> With the help of this command, you can create a new Git repository in your current directory and store all of your project's configuration and version history in a hidden.git folder.
   - **git status** -> This command displays the untracked files, changes not staged for commit and changes to be commited
   - **git add <filename>** -> This commands explains the file that changes to be commited need to be added to staging area.
   - **git commit -m "/*resonable message*/"** -> It commits to the local repository
   - **git remote add origin <repository-url>** -> It enables you to push and pull changes from a remote GitHub repository to your local repository.
   - **git push origin <branchname>** -> It transfers your changes to the relevant branch on the remote repository from the designated local branch.
   - **git branch** -> Lists all the branches in your repository, indicating the current active branch
   - **git checkout -b <newbranchname>** -> Creates a new branch with the specified name and switches to it, allowing you to work on a separate line of development.





