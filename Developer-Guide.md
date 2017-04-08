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

1. Click "Clone or download" button and copy the command

1. Create local repository on your workstation. Go to any local directory:
`git clone https://github.com/Triassic/XiaoLongBao.git`
Now you have your local git repository.

1. Sync the master branch in local repository from remote repository.  
`git checkout master`
`git pull`

## Development Steps

1. Create a branch from master for development, for example: lei.worship.fix.verse. For each feature/bug, you could have a separate branch with a meaningful name.

`git checkout -b <feature_branch>`

1. Switch from master to your feature branch.  
`git checkout <feature_branch>`

1. Modify files

1. Commit the files to the feature branch. At this point, all the changes are in your local repository only.  
`git commit -a`

1. Push the feature branch from local repository to the remote repository.  
`git push origin <feature_branch>`
    
1. Go to GitHub, create a "pull request" (merge from <feature_branch> to master).

1. For core team members only:  
    Go to the Triassic account, do the review and merge the pull request. Then delete that feature branch.

## Sync between branches
1. Get latest master
`git checkout master`
`git pull`

1. See local branches, delete obsolete branch
`git branch`
`git branch -D <branch_to_be_deleted>

1. Sync latest master branch to development branch.
`git checkout <feature_branch>`  
`git merge master`

## Reference Link:
http://docs.joomla.org/Git_for_Coders

<a name="commands"/>
# GIT Commands
1. Reset the current branch to be the same as master branch.  
`git reset --hard master`

1. See local changes
`git diff .` : untracked changes
`git diff HEAD HEAD~1` : diff between commits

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