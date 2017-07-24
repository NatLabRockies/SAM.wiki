## Contents
* [Git basics](https://github.com/NREL/SAM-private/wiki/Using-SAM-with-Git-and-GitHub#git-basics)
* [SAM's Git workflow](https://github.com/NREL/SAM-private/wiki/Using-SAM-with-Git-and-GitHub#sams-git-workflow)
* [Building and Running SAM](https://github.com/NREL/SAM-private/wiki/Using-SAM-with-Git-and-GitHub#building-and-running-sam)
* * [Windows](https://github.com/NREL/SAM-private/wiki/Using-SAM-with-Git-and-GitHub/#windows)
* * [Linux](https://github.com/NREL/SAM-private/wiki/Using-SAM-with-Git-and-GitHub/#linux)
* [Testing](https://github.com/NREL/SAM-private/wiki/Using-SAM-with-Git-and-GitHub#testing)

## Git basics
The basics of Git and GitHub are described in the [Git tutorial](https://github.com/NREL/SAM-private/wiki/Basic-git-tutorial).  This page will focus rather on the specifics of interacting with SAM through Git and GitHub desktop.  The content is developed and modified from the excellent documentation of NREL's [OpenStudio](https://github.com/NREL/OpenStudio) project on [Git and GitHub](https://github.com/NREL/OpenStudio/wiki/Using-OpenStudio-with-Git-and-GitHub)

## SAM's Git workflow
All work should be completed in feature branches created from the _develop_ branch.  Occasional  branches will be created from _develop_ to _release#_ (where # is a to-be-determined version number).  Once the _release#_ branch is sufficiently tested and polished, it will be merged to _master_.  Note, no commits or development work should be made to the _release#_ or _master_ branch unless you are authorized to modify.

Most users on a day-to-day basis should be working out of their own feature branch, test their changes, and then merge those changes into the _develop_ branch once they are tested and working as expected.  

As an overview of which branches are intended for what purpose:
* feature - branch to develop a specific feature, i.e, _batterydev_, separate from other efforts.  This can be a branch that an individual always works out of, or a branch created for a specific purpose with the intent of later deletion.
* _develop_ - the equivalent of the SVN development _trunk_, this is where the latest tested developed code lives
* release - a branch specifically created to encapsulate the features that will go in an upcoming release. 
* _master_ - the code which has been released.  After the release branch is completely polished and ready to build, it should be merged into _master_ and tagged. 
* hotfixes - a _hotfix_ branch can be created from _master_ if there are immediate patch issues to address in the released code.  Once the code is corrected, the branch can be merged into _master_ and _develop_, and the branch deleted.

![](http://nvie.com/img/git-model@2x.png)

Modified from: http://nvie.com/posts/a-successful-git-branching-model/


