1. Sign up for or log in to a github-account on https://github.com
1. Install git on your computer
1. From https://github.com/jvschw/asf.git obtain copy of repository to personal account by clicking “fork” button on right side of screen
1. Download a master copy of the repository
    git clone https://github.com/YOURUSERNAME/asf.git
1. Change directory to sit inside the top level of the repository
    cd <repository_name>
1. Set the master as the place from where you want to get future updates (only do this once)
    git remote add upstream https://github.com/YOURUSERNAME/<repository>.git
1. Get most up-to-date version of master repository
    git pull upstream master

