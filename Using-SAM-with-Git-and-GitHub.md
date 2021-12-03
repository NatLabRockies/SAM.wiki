## Contents
* [Git basics](https://github.com/NREL/SAM-private/wiki/Using-SAM-with-Git-and-GitHub#git-basics)
* [SAM's Git workflow](https://github.com/NREL/SAM-private/wiki/Using-SAM-with-Git-and-GitHub#sams-git-workflow)
* [Building and Running SAM](https://github.com/NREL/SAM-private/wiki/Using-SAM-with-Git-and-GitHub#building-and-running-sam)
* * [Windows](https://github.com/NREL/SAM-private/wiki/Using-SAM-with-Git-and-GitHub/#windows)
* * [Linux](https://github.com/NREL/SAM-private/wiki/Using-SAM-with-Git-and-GitHub/#linux)
* [Testing](https://github.com/NREL/SAM-private/wiki/Using-SAM-with-Git-and-GitHub#testing)

## Git basics
The basics of Git and GitHub are described in the [Git tutorial](https://www.atlassian.com/git/tutorials).  This page will focus rather on the specifics of interacting with SAM through Git and GitHub desktop.  The content is developed and modified from the excellent documentation of NREL's [OpenStudio](https://github.com/NREL/OpenStudio) project on [Git and GitHub](https://github.com/NREL/OpenStudio/wiki/Using-OpenStudio-with-Git-and-GitHub)

## SAM's Git workflow
Work for an upcoming release should be completed in feature branches created from the _develop_ branch.  Work for a patch to an existing release should be completed in hotfix branches created from the _patch_ branch.

Most users on a day-to-day basis should be working out of their own feature branch, test their changes, and then merge those changes into the _develop_ branch once they are tested and working as expected.  If your issue is tagged with a patch milestone, then merge the changes into the _patch_ branch. Do not merge develop into patch, if you created a branch from develop but it needs to be merged into patch, cherry-pick the relevant commits to a new branch created from patch.

As an overview of which branches are intended for what purpose:
* feature - branch to develop a specific feature, i.e, _batterydev_, separate from other efforts.  This can be a branch that an individual always works out of, or a branch created for a specific purpose with the intent of later deletion.
* _develop_ - the equivalent of the SVN development _trunk_, this is where the latest tested developed code lives
* _master_ - the code which has been released.  After the develop branch is completely polished for an annual release, it should be merged into _master_ and tagged. 
* _patch_ - a branch from master containing changes to be released in the next patch.  Commits on this branch will be tagged with patch releases as they are deployed (typically two or three per year). This corresponds to the "release" branch in the diagram below.
* hotfixes - a _hotfix_ branch can be created from _patch_ if there are immediate patch issues to address in the released code.  Once the code is corrected, the branch can be merged into _patch_ and _develop_, and the branch deleted.

![](http://nvie.com/img/git-model@2x.png)

Modified from: http://nvie.com/posts/a-successful-git-branching-model/


