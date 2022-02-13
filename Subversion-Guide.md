# Setup
1. Install TortoiseSVN - [Windows x64](https://osdn.net/projects/tortoisesvn/storage/1.14.1/Application/TortoiseSVN-1.14.1.29085-x64-svn-1.14.1.msi/)
   - Reboot your PC after this (makes sure certain features work)
2. Set-up your project folder
   - Create a new 'NDQA-Game-Chill' folder
     - Move or rename your original project folder from GitHub (append _old or _git to it) OR you can delete it
   - Right-Click your new folder & select "SVN Checkout" from the new TortoiseSVN context menu
   - Paste the link `https://svn.cunningho.me/svn/NDQA-Game-Chill/trunk` into the URL field. Click 'OK'
     - Log in with your username & password
     - Allow the download of the repository to complete

| Step 1 | Step 2 | Step 3 \
| --- | --- | --- |
| ![](https://github.com/davidflyr/NDQA-Game-Chill/blob/main/Assets/Wiki/tortoise_01.png) | ![](https://github.com/davidflyr/NDQA-Game-Chill/blob/main/Assets/Wiki/tortoise_02.png) | ![](https://github.com/davidflyr/NDQA-Game-Chill/blob/main/Assets/Wiki/tortoise_03.png) |

3. Set-up Unreal's SVN integration
   - Open the .uproject file within the project folder to open unreal
   - Click the 'Source Control' icon in the upper left area of Unreal, choose 'Connect to Source Control...'
   - Choose Subversion as the 'Provider'
     - Paste the link `https://svn.cunningho.me/svn/NDQA-Game-Chill` into the Repository field (no /trunk at the end)
     - Put your username goes in the 'Username' field
     - Put '/tags' (no quotes) in the 'Labels Directory Field'
     - Put your password in the 'Password' field
     - Click 'Accept Settings'
   - The source control icon in the upper left should now be green

| Files | Folders |
| --- | --- |
| ![](https://github.com/davidflyr/NDQA-Game-Chill/blob/main/Assets/Wiki/unreal_01.png) | ![](https://github.com/davidflyr/NDQA-Game-Chill/blob/main/Assets/Wiki/unreal_02.png) |

# Working with subversion

TL:DR - Make sure you sync/update your project folder before doing any work, and check your files back in if you are done with them (don't leave them checked out overnight for example).

## In Unreal
Using Unreal's built in Source Control feature is probably going to be the most convenient for most people to use, on most occasions.
### Icons
Unreal will display icons on files indicating their status:

![](https://github.com/davidflyr/NDQA-Game-Chill/blob/main/Assets/Wiki/unreal_03.png)

### Menus
#### Right Click
Right clicking on an individual file will present you with a 'Source Control' context menu to perform various actions. Additionally right clicking on a folder will let you 'Sync' the folder (grab the most recent files from the repo).

| Files | Folders |
| --- | --- |
| ![](https://github.com/davidflyr/NDQA-Game-Chill/blob/main/Assets/Wiki/unreal_04.png) | ![](https://github.com/davidflyr/NDQA-Game-Chill/blob/main/Assets/Wiki/unreal_07.png) |

#### Making Commits
Clicking on the 'Source Control' icon in the upper left will allow you to click 'Submit to Source Control' and you can make a commit through the subsequent dialogue box.

| Step 1 | Step 2 |
| --- | --- |
| ![](https://github.com/davidflyr/NDQA-Game-Chill/blob/main/Assets/Wiki/unreal_05.png) | ![](https://github.com/davidflyr/NDQA-Game-Chill/blob/main/Assets/Wiki/unreal_06.png) |


## In TortoiseSVN
You can also use TortoiseSVN to make commits, update your project and WAY more. It is more featured than Unreal's integration, but also more complex. It is especially helpful when you need to submit files to source control that aren't part of the Unreal project folder. TortoiseSVN will draw similar icons on folders & files to show their status in Subversion.

![](https://github.com/davidflyr/NDQA-Game-Chill/blob/main/Assets/Wiki/tortoise_06.png)

All of TortoiseSVN's features can be accessed via it's right click context menus:

| Update & Commit | More |
| --- | --- |
| ![](https://github.com/davidflyr/NDQA-Game-Chill/blob/main/Assets/Wiki/tortoise_04.png) | ![](https://github.com/davidflyr/NDQA-Game-Chill/blob/main/Assets/Wiki/tortoise_05.png) |