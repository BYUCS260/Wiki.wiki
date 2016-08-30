# Github Tutorial (Getting Started)

### If you really want to get started learning to utilize git, check out this [tutorial](https://try.github.io/levels/1/challenges/1)

But, to get you started here are some basic steps so that you can begin working on your labs:

1. Check to see if you already have git installed by entering `git` into your terminal
1. If not, Download git for <a href="http://git-scm.com/downloads">your OS</a>.
1. Tell Git your name so your commits will be properly labeled.
<pre>
git config --global user.name "YOUR NAME"
git config --global user.email "YOUR EMAIL"
</pre>
1. Create an <a href="https://github.com">account</a> at github.com.

### If you're going to be doing a lab, you'll want to make sure to utilize the link for that lab to get started.

1. Once you "Accept the assignment" on github classroom, it will create a new repository for you and grant you access to it on github. In order to get going working on the lab there are a few steps you should take.
1. [Clone the repository](https://help.github.com/articles/cloning-a-repository/#platform-linux) to your preferred working environment, as well as your EC2 server (if you don't prefer to work there), and [rename the folder](http://www.liamdelahunty.com/tips/linux_rename_directory.php) to be lab1 (or lab2, etc).
1. Now you should be ready to work! Utilize the readme.md on github to get some instructions, you could try reading it in a text editor... but it gets confusing.
1. While you work, utilize the following sequence to upload your files to github:
```
git status (lists files that were changed)
git add [file names to add/update]
git commit -m "[message describing what changes were made briefly]"
git push
```
1. Once you finish working, make sure to update github once more, and then submit to learningsuite a link to the live running lab. Since you followed this like an awesome person, we already have the link to your code.



----

##### If you're not working on a lab yet: 
1. Go to your github.com tab in your web browser, login to your git account, click on the repositories button and the green "New" button to create a new repository.  The following page will show you how to set up your project from the command line.
1. Enter the following commands to set up the project
<pre>
git init
git add .
git commit -m 'First Commit'
git remote add origin https://github.com/yourUserName/projectname.git
git push -u origin master
</pre>
1. Now you should be able to see your project files in the github.com browser window.



