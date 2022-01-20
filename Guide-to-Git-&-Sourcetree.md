# Intro

## What is Git?
Git is a Version Control Software (VCS). Another kind of VCS you may be familiar with through work is Perforce. The purpose of using git is several fold:
1. Allow remote collaboration
2. Have all files in a central location - no need to send files over discord, google drive, etc.
3. Versioning (it's in the name!) is built in - no need to make v1, v2, etc files to go back to in the event of an issue

This is only scratching the surface of course, but this is the gist of why & how we are using it.

## What is Sourcetree?
Sourcetree is a GUI for git - kind of like if you have ever used P4V at work. Basically Sourcetree is a convenient way to interact with git, the alternative being the command line. Sourcetree is how you will 'push' your changes to others, and 'pull' others' changes down from the cloud - basically syncing your work.

## Important Terms
Here are some important terms that relate to Git. An important note is that many of these terms can be used as a Noun & a Verb (example: "I made a commit" "To commit something")
* Local - For something to be local means that it exists only on your computer's storage
* Remote - For something to be remote means that it exists on the central Github repo - "The Cloud"
* Commit - A commit is an entry of updated files to the repo, coupled with a summary/description of those changes. Think of it like a changelist!
* Push - Pushing is to Upload, specifically any commits that that are Local
* Pull - Pulling is to download, specifically any commits that are Remote
* Fetch - Fetching is to check to see if any changes exist on the Remote, basically a manual check if you are up to date with others
* Branch - A Branch is an isolated work environment that does not affect other branches. Main is the default branch, you can create additional branches.
* Merge - A Merge occurs when you wish to merge one branch into another - for example merging your personal branch into 'main' (or vice versa)

***

# Guide

_Disclaimer - this guide is intended to be followed in a group environment. If you are looking at this after the initial walkthrough of this guide, talk to Nick for help_

## Part 1 - Creating your branch
Everyone will have a branch that will be their primary working space. This will prevent our 'main' branch from being unstable & stepping on other people's toes while doing your own work.
1. In SourceTree - Clone the repository 'https://github.com/TheNickOfTime/gamechill-git-test.git'
2. In SourceTree - Create a 'Branch' via the branch button. Name it your first name, in lowercase - for example 'nick'.
3. In SourceTree - Verify that your branch is active, it should be bolded in the left column.
4. In File Explorer - Open your cloned project folder, double click on 'gitest.uproject' to open the project in Unreal.

## Part 2 - Working in your branch
When working in your branch, it is an isolated environment. You can update your branch with your own work by making 'Commits.' You select what files are in a commit by 'Staging' them in SourceTree. These 'Commits' remain only on your local PC until you 'Push' your 'Commits' to the 'Remote.'
1. In Unreal - In the content browser, right click and create a 'Blueprint Class.' Select 'Actor.' Name it something unique, like your favorite fruit.
2. In Unreal - Save all your work (ctrl + shift + s)
3. In SourceTree - Click on the 'File Status' tab under the 'Workspace' header (also make sure you haven't switched branches).
4. In SourceTree - Stage your file by clicking the '+' icon next to it in the 'Unstaged Files' area.
5. In SourceTree - Type a description/summary into the box at the bottom of the screen
6. In SourceTree - Click 'Commit' (then 'Push' if you did not have the box checked 'Push changes immediately to origin/main')

## Part 3 - Understanding other branches
As mentioned, your 'Branch' is an isolated work environment. You can observe this by selecting someone else's 'Branch.' 
1. In SourceTree - Click on 'Remotes' in the left-hand sidebar. Expand the 'origin' dropdown.
2. In SourceTree - Select someone else's branch, double click it and 'Checkout' it - make sure that branch is bolded under the 'Branches' header.
3. In Unreal - Look in the content browser, your files will not be there (because this is not your branch!!!) and someone else's will be instead.
4. In SourceTree - Select the 'main' branch from the 'Branches' header om the left-hand sidebar
5. In Unreal - Look in the content browser, your files and anyone else's will not be there.

## Part 4 - Merging branches
At some point your work in your branch will reach a point of stability, or will otherwise be ready to be part of another branch (like the 'main' branch). You do this by 'Merging' your branch into another. Most of the time you will be merging your personal branch into 'main'(or vice-versa) - but it is important to understand that really any branch can be merged into another. For example, you could merge someone else's personal branch into your own personal branch. It is also important to understand that once you merge your branch into another, your branch will not have the changes from that branch - an additional merge of that branch into your would be necessary.
1. In SourceTree - Make sure 'main' branch is still selected under the 'Branches' header in the left-hand sidebar
2. In SourceTree - Right click on your own branch from the sidebar. Select the option to "Merge 'your-branch' into current branch" and click 'ok'
3. In SourceTree - Push your changes (and Pull to get other's changes - might need to 'Fetch' first to see other's pulls)
4. In Unreal - Look in the content browser - you should see your files, as well as everyone else's
5. In SourceTree - Select your branch again.
6. In Unreal - Look in the content browser - you will only see your files (it is not up to date with main)
7. In SourceTree - With your branch selected, right click on 'main'. Select the option to "Merge 'your-branch' into current branch" and click 'ok'
8. In Unreal - Look in the content browser - you should see your files, as well as everyone else's (your branch is now up to date with main)
