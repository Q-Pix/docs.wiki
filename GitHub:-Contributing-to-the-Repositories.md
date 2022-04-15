# Introduction

It is important to keep all software and updates to software following the same set of standard procedures. This set of pages will document how software is to be editted by developers and how new releases are published, along with including tips for package managers.



# Outline
1. Make an Issue
2. Make a feature or a bugfix branch
3. Make your edits and test them
4. Merge into develop




# Step 1: Initiating an Update/Addressing Issues 

GitHub uses issues as a method of documenting and keeping track of problems in the repository. That being said, issues don't have to be saved just for problems. It is also a great way to keep track of changes you plan to make, bring up changes you want someone else to make, point out problems, or suggest improvements and features. Ultimately, issues help the group keep track of exactly what is going on in the repository and keep track of any changes that are made. If issues are used correctly, while you may forget what you did 3 months ago, there will always be a record of every change you make to the repository.

The Issues log can be found by clicking the **"Issues"** tab in the top left of the repository (right under the repository name)

![Finding_Issues_Log](https://user-images.githubusercontent.com/50931637/140948800-1c5a07ed-add1-43f3-926e-ed41cfecddf2.png)

Go to the Issues log and click the **"New Issue"**. It will give you an opportunity to add a title (which should be something short, but adequately describe what needs to be done), and a comment (which should thoroughly explain the issue so someone else can understand what is going on). When you have adequately outlined your issue, click **"Submit new issue"**.

Once you have submitted an issue, it will be listed in the Issues log with a green dot showing its open. Under the title of the issue will be a number which is the number assigned to your issue. You will need this number for documenting/tagging anything you will be doing related to your issue.

![Issue_Number](https://user-images.githubusercontent.com/50931637/140947459-69ccaabc-b84b-40b9-a29b-50469732a207.png)




# Step 2: Make a feature/bugfix branch

The type of branch doesn't necessarily matter to the workings of the system, however it is good to keep track of the purpose of your branch via its name. It is also important to keep it associated with the issue that you started by including the issue number in the name. If at this point you have not made an issue yet, stop, and make an issue before continuing.

The naming convention for naming these branches is [feature/bugfix]/[issue number]. For example, if I started an issue explaining that I wanted to add a feature to the repository and was assigned issue #17, I would name the branch "feature/17". Another example, if I found a bunch of typos in the code and started an issue explaining that, and was assigned issue #5, the branch would be named "bugfix/5".

In general feature branches are used to make new additions or features to the code, while bugfix branches are used to fix something already in the code without adding anything new. If you have a large project that is a little of both, don't be afraid to break it up into multiple steps - features and bugfixes. 

Feature/bugfix branches can be made locally from your own command line, and are only to be made off of develop.

```
$ git checkout -b develop                                   // gets you into the develop branch
$ git pull --all                                            // makes sure your develop branch is up to date
$ git checkout -b <your branch name here>                   // creates a new branch with your branch name
$ git push --set-upstream origin <your branch name here>    // creates and sets upstream to be the remote repository
```

Those commands should create and place you in a new feature/bugfix branch with your given branch name. This branch should be identical to develop at the time of creation. 




# Step 3: Make your edits and test them

Now you can start working on addressing the issue you started in step 1. There aren't too many guidelines here, but the important thing is that while your feature/bugfix branch is wide open (anything goes), the develop branch needs to be able to be built and run. Therefore once you think you have fixed the problem, it is important that you test the code in your feature/bugfix branch before attempting to merge it back into the develop branch.




# Step 4: Merge into develop

At this point, you have started an issue, checked out a new feature/bugfix branch named after the issue number, made your additions/edits, tested them and everything works properly. Now it is time to merge your branch back into develop.

```
$ git status                                                                   // shows the status of the branch including which files are to be committed and which will be left out
$ git add <insert files to add for commit>                                     // add any files that you purposely changed and need to be included in the commit -- THIS COMMAND CAN BE RUN MORE THAN ONCE FOR MORE FILES
$ git commit                                                                   // commits the given files 
$ git push origin <branch name here>                                           // pushes the branch upstream to github
$ git checkout develop                                                         // moves you to the develop branch
$ git pull --all                                                               // makes sure your develop branch is up to date
$ git merge -m "Describe the reason for your branch here." <branch name here>  // merges your branch into develop. In the message, answering why is more important than saying what you did
$ git push origin :<branch name here>                                          // pushes your change back upstream and deletes your branch so people can't see it
$ git branch -d <branch name here>                                             // deletes the branch so you can't see it
$ git tag -a -m "Describe the reason for your branch here" <branch name here>  // tags the develop branch with the old branch name. Again for the message, why is more important than what you did.
$ git push ; git push --tag                                                    // pushes the develop branch and tag upstream to github
```

At this point, you have merged your branch with develop and pushed the changes back upstream to GitHub. You should be able to go to the online repository and check 1) you can see your changes in the develop branch, and 2) you cannot see your feature/bugfix branch anymore. If both of these are good, the only thing left is to go back to the Issues log, click your issue and close it.