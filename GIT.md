# For the basic user
* Go to https://github.com/jvschw/asf.git and obtain a personal copy of the asf repository by clicking the “Download ZIP” button on right side of screen

# For the basic github user
* Sign up for or log in to a github-account on https://github.com
* Install git on your computer
    ```git clone https://github.com/CoSMoMVPA/CoSMoMVPA.git```
* From https://github.com/jvschw/asf.git obtain copy of repository to personal account by clicking “fork” button on right side of screen
* Download a master copy of the repository
    ```git clone https://github.com/YOURUSERNAME/asf.git```
* Change directory to sit inside the top level of the repository
    ```cd asf```
* Set the master as the place from where you want to get future updates (only do this once)
    ```git remote add upstream https://github.com/YOURUSERNAME/asf.git```

# For the eventual contributor
* Get most up-to-date version of master repository
    ```git pull upstream master```
* Make a new branch in order to make changes to eventually be sent to github
    ```git checkout -b <branch_name>```
* Make your proposed changes to a file
* Add the change to the current branch
    ```git add <fileName>```
* Commit the added change
    ```git commit –m “Brief descriptive message of changes”```
* Send committed branch to github
    ```git push origin <branch_name>```
* Go to <YOURUSERNAME>/asf at github, select the appropriate branch name and send a pull request
* Delete unnecessary branch
    ```git branch –d <branch_name>```
* Switch back to master branch, if desired
    ```git checkout master```