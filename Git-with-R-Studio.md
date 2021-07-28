# On this page: 
- [Clone the repository to your computer](#clone-the-repository-to-your-computer)
- [Ask for permission](#ask-for-permission)
- [Create a branch](#create-a-branch)
- [Pull & Push to Github](#pull--push-to-github)
- [Create a pull request](#all-done-with-your-branch--want-to-merge-to-main-create-a-pull-request)
- [FAQ](#faq)

## Clone the repository to your computer 
To have the R code, the first step is to clone the project to your computer. 
1. Open R studio. Go to **File > New Project ... > Version Control > Git**.  
(🚨 Git not found? [Here is the solution.](https://github.com/MSSI-urban/Sus/wiki/Git-Troubleshooting#git-not-found))
2. Fill in the URL & name. **Browse** to select a folder of your choice. **Create Project**.

Field                      |  Value
:--------------------------|:-------------------------
Repository URL             |  `https://github.com/MSSI-urban/Sus.git`
Project directory name     |  `Sus`

![](https://user-images.githubusercontent.com/45517534/126996373-bebc0e63-f5b1-4d02-9837-52770a005d1e.png) | ![](https://user-images.githubusercontent.com/45517534/126996377-b4ca8263-a140-47b9-98b1-50c804cf93cc.png) |  ![](https://user-images.githubusercontent.com/45517534/126999818-1810e2c8-3ffd-4335-9dfd-19d4a0da8384.png)
:-------------------------:|:-------------------------:|:-------------------------:
3. Wait for the project to load. And your project should open! 🎉 

## Ready to push your code? Ask for permission & Create a branch! 
### Ask for permission 
To protect this project's property, only invited collaborators can make changes. 
1. Please send a message to the dev team or Professor David Wachsmuth to be invited as a collaborator.
2. You should receive an invitation by Github via email in the next few minutes.
3. Didn't receive the email? Click on [this link](https://github.com/MSSI-urban/Sus/invitations).

Yayy, now you are a collaborator. 🎉 

### Create a branch
To protect the production version of this project, we use branches to separate collaborators' work.

1. Make sure you are on `main`. 2. Pull the most recent project. 3. Click on the purple icon.  

![](https://user-images.githubusercontent.com/45517534/127046936-240d4bae-e70e-4d28-befc-460d82e19aba.png)

4. Let's name our branch `yeh`. 5. `Add Remote...` with the same name. 6. Click Add and Create!  
 
![](https://user-images.githubusercontent.com/45517534/127047847-bb2493dd-e8e4-4a6f-967b-554cc8d713da.png) | ![](https://user-images.githubusercontent.com/45517534/127047760-20b5555d-2147-4330-b46d-8b353915bbf9.png) | ![](https://user-images.githubusercontent.com/45517534/127359783-c16e8d82-981d-496d-9bd0-2d954545bf30.png)
:-------------------------:|:-------------------------:|:-------------------------:

You should see it now as in the 3rd image. Donezo! 🎉 

## Pull & Push to Github
🚨 [What is Pull & Push?](#q-what-is-pull--push)

Before we `push`, we always do a `pull` to make sure we have the most recent version of the project.
1. Make sure you are on your LOCAL branch in R studio.  
![](https://user-images.githubusercontent.com/45517534/127359783-c16e8d82-981d-496d-9bd0-2d954545bf30.png)
2. Go to Terminal tab in R studio (on the right of Console tab).
3. Type in `git pull --rebase origin main`. Press Enter.

Now you can push! 
1. Make sure you `commit` all files with changes.
2. Use `push` button in R studio.

Pushed! 🎉 

## Finally done with your work & want to merge to main? Create a pull request! 
🚨 [What is a Pull request?](#q-what-is-a-pull-request)   
1. Click on the [**Pull requests**] tab on https://github.com/MSSI-urban/Sus/ or go to https://github.com/MSSI-urban/Sus/pulls.
2. Click on **New pull request**.
![new pull request](https://user-images.githubusercontent.com/45517534/126873510-be2c8855-3545-436e-b76d-c505305f3427.png)
3. Compare your branch

   ![compare branch](https://user-images.githubusercontent.com/45517534/126872857-ec611dba-23f6-4db8-84a9-7c5faead2d54.png)

4. If everything looks good it should say **Able to merge**, then click on **Create pull request**
    ![able to merge](https://user-images.githubusercontent.com/45517534/126873253-6c2bd3fc-d4a7-4331-85e6-416c5ac46885.png)

You are done! Professors will review and merge your request. 🎉 


# FAQ
##### Q: Will I lose my commits if I committed before creating a branch?  
A: No you will not! 😃 
##### Q: What is Pull & Push?  
A: You can think of Pull / Push as login / logout for Github. At the beginning of the workday, you do a pull (get yourself the most updated version of the project). At the end of your day, you push the changes made during the day.  
🚨 Good practice: Always pull before you push! 😃 
##### Q: What is a Pull request?  
A: You can think of a pull request as 'I am done with my part of the project and I want it published!' or 'I have a big chunk of code that I want in the published version'. In those cases, create a pull request! 😃 