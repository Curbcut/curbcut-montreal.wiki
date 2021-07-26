# In this page: 
- [Clone the repository to your computer](#clone-the-repository-to-your-computer)
- [Ask for permission](#ask-for-permission)
- [Create a branch](#create-a-branch)
- [Push to Github](#push-to-github)
- [Create a pull request](#all-done-with-your-branch--want-to-merge-to-main-create-a-pull-request)

## Clone the repository to your computer 
The first step to have the R code, you would need to clone the project to your computer. 
1. Open R studio. Go to **File > New Project ... > Version Control > Git**
2. Fill in the fields. Use **Browse** to select a folder of your choice.

Field                      |  Value
:--------------------------|:-------------------------
Repository URL             |  `https://github.com/MSSI-urban/Sus.git`
Project directory name     |  `Sus`

![](https://user-images.githubusercontent.com/45517534/126996373-bebc0e63-f5b1-4d02-9837-52770a005d1e.png) | ![](https://user-images.githubusercontent.com/45517534/126996377-b4ca8263-a140-47b9-98b1-50c804cf93cc.png) |  ![](https://user-images.githubusercontent.com/45517534/126999818-1810e2c8-3ffd-4335-9dfd-19d4a0da8384.png)
:-------------------------:|:-------------------------:|:-------------------------:
3. Wait for the project to load. And your project should open. :tada:

## Ready to push your code? Ask for permission & Create a branch! 
### Ask for permission 
To protect this project's property, only invited collaborators can make changes. 
1. Please send a message to the dev team or Professor David Wachsmuth to be invited as a collaborator.
2. You should receive an invitation by Github via email in the next few minutes.
3. Didn't receive the email? Click on [this link](https://github.com/MSSI-urban/Sus/invitations).

Yayy, now you are a collaborator. :tada:

### Create a branch
To protect the production version of this project, we use branches to separate collaborators' work.
1. 
2.
3. 

## Push to Github
Before `push`, we always do a `pull` first to make sure we have the most up-to-date version of the project.
1. Make sure you are on your LOCAL branch in R studio
2. Go to Terminal tab in R studio (on the right of Console tab)
3. Type in `git pull --rebase origin main`. Press Enter

Now you can push! 
1. Make sure you committed all files with changes.
2. Use push button in R studio.

## Finally done with your work & want to merge to main? Create a pull request! 
1. Click on the [Pull requests] tab on https://github.com/MSSI-urban/Sus/ or go to https://github.com/MSSI-urban/Sus/pulls
2. Click on **New pull request**.
![new pull request](https://user-images.githubusercontent.com/45517534/126873510-be2c8855-3545-436e-b76d-c505305f3427.png)
3. Compare your branch

   ![compare branch](https://user-images.githubusercontent.com/45517534/126872857-ec611dba-23f6-4db8-84a9-7c5faead2d54.png)

4. If everything looks good it should say **Able to merge**, then click on **Create pull request**
    ![able to merge](https://user-images.githubusercontent.com/45517534/126873253-6c2bd3fc-d4a7-4331-85e6-416c5ac46885.png)

You are done! Professors will review and merge your request. :tada: