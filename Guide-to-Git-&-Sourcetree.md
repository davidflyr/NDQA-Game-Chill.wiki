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
* Branch - A Branch is an isolated work environment that does not affect the 'Main' branch (which is itself a branch, but is the 'default' so to speak).
* Merge - A Merge occurs when you wish to merge your stable changes from a personal branch into the main branch