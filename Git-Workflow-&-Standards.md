# Workflow
Working in git is how we collaborate - below is a general example of what your workflow in git should look like! 

1. Merge main branch into your name branch (makes your branch up to date with main)
2. Work in your name branch, making commits, etc (never work directly in main branch)
3. Merge your name branch into main branch (when your work is ready/stable)
4. Rinse, Repeat!

# Standards
### Working in your name branch
Everyone has a branch named after them, for example I have a branch 'nick'. Your name branch is pretty much the only place you should actively work in - we do not work directly in main branch. The reason for this is stability and to avoid stepping on each other's toes.

### Working in test levels
To avoid instability and merge conflicts in main levels, it is important to work in test levels while working on non-level related work (blueprints, etc). In the Unreal project folder, there will be a folder 'Test' with sub-folders with everyone's names - this is where you can create your own test level(s).

### Merge Conflicts
Only one copy of a file can exist, and git does not support file locking. This means that multiple people could be editing the same file in different ways at the same time. If the same file gets merged by multiple people from the same last commit, you will encounter a merge conflict! **In this case, it is important to choose the more valuable version of the file.** If someone was making meaningful edits to a level, and you accidentally committed edits that aren't important - the version of the file with meaningful edits is more important! A way to avoid merge conflicts is to only stage the necessary files when making a commit.

### Large Files
The goal is to keep the project folder as small as possible! Unfortunately GitHub doesn't give us unlimited storage for free, so we have to be careful with what gets imported to the project. Because of this, importing large files or asset packs is something that needs to be considered on a case by case basis - reach out to Nick & David.

# FAQ
### My name branch is out of date with main!
That's fine! You can merge main branch into your name branch at any point to get the latest files from the main branch. Be aware of merge conflicts if you have made edits to files that have since been updated in main branch.

### Can I merge branches other than my named branch & main?
Yes! In git you can merge any branch into any other branch. For example, if you need work from someone else's name branch, you can merge their name branch into your name branch. It's important to keep in mind that if the branches have work on the same file, like a level, you might encounter a merge conflict.