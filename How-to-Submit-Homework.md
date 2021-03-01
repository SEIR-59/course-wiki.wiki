[![General Assembly Logo](https://camo.githubusercontent.com/1a91b05b8f4d44b5bbfb83abac2b0996d8e26c92/687474703a2f2f692e696d6775722e636f6d2f6b6538555354712e706e67)](https://generalassemb.ly)

# Homework Submission Guide 

[Homework submission Google Form](https://docs.google.com/forms/d/e/1FAIpQLSdX0ZLUuiAgusabQ0aydqvVIsbYnLkoRZyH8Wm4uDXNEv-tEA/viewform?usp=sf_link)

You will receive homework every evening at about 4:50pm EST -- please have it submitted for grading by 9:00am EST the next morning! Sometimes there will be too much homework to complete, and sometimes you might just get stuck and not get everything done, and that's totally okay. 

It's a good idea to set a limit for how long you work on the homework: generally speaking, you want to dedicate about four to five hours each night (set a cutoff of midnight - 1am EST). You want to be properly rested for the next day's learning.

## 1. Get your homework
 
To access your homework, you will pull the files from Github. Fork and clone down the repo for that evenings homework.

`git clone [forked repo name]`


## 2. Complete your homework

Work on your homework in the cloned repo on your desktop for that particular day.

- Some homework will come with **starter code** and you can start coding directly in the provided files inside the repo according to the instructions.

- If homework does not come with starter code, you will need to create the necessary folders and files inside the repo.

- At certain intervals in your homework markdown, you will be given prompts to commit your work to git. Please follow these prompts because they are an important part of grading your work.


## 3. Commit your work to your local Git repo

* To submit your homework after you have followed all the commit prompts
  1. commit it on your local Git repo
  2. push it to your repo on Github. 
  
The overall process looks like this: in the root folder of your class repo you will run the following commands:

```
git add .
git commit -m 'my commit message'
git push origin master
```

But first, let's commit to your local, checking on the status of your files along the way. See the status of your homework files with `git status`:  


![git_status_1](https://i.imgur.com/KELpXju.png)

The above shows that the homework file has been changed but not staged for commit. To stage the file, type `git add .`

![git_add](https://i.imgur.com/Ggj8l8R.png)

Then, type `git status` again to see that it has been staged:

![git_status_2](https://i.imgur.com/YhEGiou.png)

This shows that the file is staged, but not committed. To commit the changes, type `git commit -m 'my commit message'`. Make sure your commit messages are short and descriptive of the changes.

![commit](https://i.imgur.com/TlGECHT.png)

Terminal output should look like this after committing:

![commit2](https://i.imgur.com/G43fq9p.png)



## 4. Push your commits to Github

Now push your commits to Github with `git push origin master`.

- Note that you are pushing to `origin` **not** `upstream`. Your forked repo in this case is your **origin**, and this is where you want to push your homework.

![git_push_1](https://i.imgur.com/hpMwZba.png)

Terminal output will look like this:

![git_push_2](https://i.imgur.com/iDt0ZkS.png)

- Now your folders and files should appear in your repo on Github. 


## 5. Submit via Google Form

Your homework is submitted via [this Google Form](https://docs.google.com/forms/d/e/1FAIpQLSdX0ZLUuiAgusabQ0aydqvVIsbYnLkoRZyH8Wm4uDXNEv-tEA/viewform?usp=sf_link).


We want to hear about your wins, struggles, and comments to help us grade assignment and to help address any sources of confusion. If you submit an incomplete assignment but leave us notes about what you struggled with, we are much more likely to mark as complete.

## Congrats! Your homework is submitted!

You will receive feedback from us via email. If you have questions about your feedback, please reach out to the homework grader **via Slack**.

If you do not receive a feedback email for one of your homework submissions within 3 days, please reach out to your homework grader and class IA **via Slack** to have it sent again. 