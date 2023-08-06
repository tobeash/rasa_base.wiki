# Feeling safe in your branch 🦺 <a id='branch'></a>

When you want to make any change in this project, always think of doing these changes in your own branch - your own copy of the existing version.

As soon as you decide to change anything within this project, GitHub will ask you whether you want to make these changes directly into the main branch (which is called "main") or if you want to make a new branch. When faced with this decision it is almost always better to make these changes in a new seperate branch. That way if you ever make a mistake it will only be a mistake in your own personal branch where it might be easier to fix.

Using this approach, each branch is just a copy of the main branch with some additional changes. Each time you make changes you do something will call a "commit". A commit is some confirmed change which you made inside a branch. One branch can have many different commits each making changes to different files. However all these changes should somehow be related. 

For example imagine you have two different tasks: 
- for some reason we want to have photos of each member of our team on github
- you promised to work on an intent called `amazingly_cool_intent`

In such a scenario it would be great if these two tasks were seperated - each would have its own branch. These branches are both copies of the original main branch, and so each will have its own different commits (changes). Perhaps `photo_branch` will have changes in form of some .jpg documents being added while `my_new_intent` branch will have some changes of .yaml files. 

If you were working on many different unrelated tasks in one branch it would be extremely difficult to navigate yourself in all those changes!

Doing seperate tasks in seperate branches makes sure that everyone knows where his/her current work is located and that other people do now intefere with it. Once you are done with your changes you just "request" for your changes to be "merged" (incorporated) into the main branch - because in the end all the changes should end up there! This request is called a "pull request" and usually someone more experienced will confirm that there are no conflicts with any other possible changes that may have been added to the main branch in the meantime (perhaps someone already merged his own branch with only one photo while you have all of them!).

Video demonstration of how to do these steps:
- [making a change in a file](https://youtu.be/WSWnch-SyPM?t=135)
- [commit change to a new branch](https://youtu.be/WSWnch-SyPM?t=235)
- [switch to new branch](https://youtu.be/WSWnch-SyPM?t=290)
- [making a pull request for merge](https://youtu.be/WSWnch-SyPM?t=467)

:boom: Please note that the GitHub from video might not always look exactly the same, however is good enough (for example master branch is what we call main etc.)
