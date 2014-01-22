##### Table of Contents  
[GitHub Upstream Account](#upstream)  
[GIT repository on GitHub](#repo)  
[GIT Steps for development](#steps)  
[GIT Commands](#commands)  
[Eclipse](#eclipse)  
[Web server & Database](#db)  

<a name="upstream"/>
# GitHub Upstream Account
Account Name: Triassic

<a name="repo"/>
# GIT repository on GitHub
https://github.com/Triassic/XiaoLongBao

<a name="steps"/>
# GIT Steps for Development

## Initial Steps
1. Login to your own GitHub account.

1. Goto: https://github.com/Triassic/XiaoLongBao

1. Click "Fork" to fork the repository from Triassic to your own account. Now, you should have the remote repository on your account.

1. Create local repository on your workstation. You should have the "origin" repository reference points to the remote repository on your GitHub afterward.  
`git clone https://github.com/<Your Account>/XiaoLongBao.git .`

1. Setup the upstream repository reference on your local repository.  
`git remote add upstream https://github.com/Triassic/XiaoLongBao.git`

1. Sync the master branch in local repository from upstream repository.  
`git pull upstream master`

1. Sync the remote "origin" repository from the local master branch.  
`git push origin master`


## Development Steps

1. Create a branch from master for development, for example: feature-dev.  
`git branch feature-dev`

1. Switch from master to  feature-dev.  
`git checkout feature-dev`

1. Modify files

1. Commit the files to feature-dev branch. At this point, all the changes are in your local repository only.  
`git commit -a`

1. Push the feature-dev from local repository to the remote "origin" repository.  
`git push origin feature-dev`
    
1. Do the "pull request" on the feature-dev branch in GitHub.

1. For core team members only:  
    Go to the Triassic account, do the review and accept the pull request.

## Sycn with upstream
1. Switch to master branch in local repository.  
`git checkout master`

1. Sync the master branch in local repository from upstream repository.  
`git pull upstream master`

1. Sync to the remote origin repository from the master branch in local repository.  
`git push origin master`

## Sync between branch
1. Switch to development branch.  
`git checkout feature-dev`

1. Sync the development branch from master branch.  
`git merge master`

## Reference Link:
http://docs.joomla.org/Git_for_Coders

<a name="commands"/>
# GIT Commands
1. Reset the current branch to be the same as master branch.  
`git reset --hard master`

1. Delete branch in the remote repository.  
`git push origin --delete <BranchName>`

1. To test the pull request, also please go to the pull request and check the command line.  
`git pull https://github.com/<UserName>/<RepoName>.git <BranchName>`

1. Merge tool  
`git mergetool`

<a name="eclipse"/>
# Eclipse
1. Download Eclipse
1. Install plugins: Help -> Install New Software
1. Set "Work with" to: Kepler - http://download.eclipse.org/releases/kepler 
   (If you are using kepler version. Chooses the right release repository based 
    on your eclipse version)
1. Install PHP Development Tools (PDT)
1. Install Eclipse GitHub integration with task focused interface
1. Install Java Implementation of GIT

## Reference Link:
http://docs.joomla.org/Working_with_Git_and_Eclipse#Installing_Eclipse_with_PHP_and_Git

<a name="db"/>
# Web server & Database
We have a lot of choices, you can choose one from the followings:

1. XAMPP (Appache, PHP, MySQL and FTP) 
URL: http://www.apachefriends.org/en/xampp.html

1. LAMP, MAMP, WAMP

1. Apache and MySQL standalone