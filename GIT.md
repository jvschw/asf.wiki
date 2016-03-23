* Sign up for or log in to a github-account on https://github.com
* Install git on your computer
* From https://github.com/jvschw/asf.git obtain copy of repository to personal account by clicking “fork” button on right side of screen
* Download a master copy of the repository
```git clone https://github.com/YOURUSERNAME/asf.git```
* Change directory to sit inside the top level of the repository```cd <repository_name>```
* Set the master as the place from where you want to get future updates (only do this once)
```git remote add upstream https://github.com/YOURUSERNAME/<repository>.git```
* Get most up-to-date version of master repository
```git pull upstream master```