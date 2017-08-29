## Setup
Today we'll be modifying the [DResSUP](http://dressup.library.ucla.edu/) website to include a page about each of you guys, the participants. To do this, we'll practice using some the git commands that we've learned so far and apply them on the repository that hosts the website. First, we'll want to fork the [DResSUP repository](https://github.com/dressupucla/dressupucla.github.io) to your own Github account. The fork button should be in the top right of the repository page. 

![Fork button location](https://raw.githubusercontent.com/dressupucla/dressupucla.github.io/master/images/wiki.png)

Next, we'll want to clone the repository from your account to your local machine. Open up the command prompt (Windows) or terminal (Mac) and type in the following commands:

```
git clone https://github.com/bensonhan/dressupucla.github.io.git
cd dressupucla.github.io.git
```

Now you're in the folder that contains all the files that make up the website. To view the files in the folder use 'dir' if you're using the command prompt and 'ls' if you're using the terminal. To build and see the local copy of the website:

```
bundle install
jekyll serve --baseurl "" --port 4000
```

This will serve up a copy of the website hosted on your local machine. Open up a web browser (I use Chrome) and navigate to 'localhost:4000' and voilà! 

## Adding your page!
While that was cool, here's where the real fun begins! Now we're going to be making and adding your own personal profile pages. When we're done, the pages will show up under the participants tab on the live website at [DResSUP participants](http://dressup.library.ucla.edu/participants/). Let's begin!

Back in the command prompt/terminal (or you can even use the file explorer for this part), go to the `_people` folder. In this folder, create a markdown file using your first and last name separated by an underscore for the title. You can do this in multiple ways. Personally, I prefer using a code editor (Dawn and I both would like to recommend [VSCode](https://code.visualstudio.com/)) but a text editor like Notepad works just as well. As long as the file named correctly and saved as a markdown file `~.md`, it will work. 

Before you can begin writing, it is crucial to append the following to the top of the markdown page.  

```
---
layout: people
display_name: 
title: 
picture: 
twitter: 
github: 
email: 
role: participant
session: summer-17
---
```

This is called the front matter and will let Jekyll know what type of file you're creating and certain key links and characteristics to display on the website. Here's my personal one as an example.

```
---
layout: people
display_name: Benson Han
title: Digital Projects Assistant
picture: benson_han
twitter: bensonjaminhan
github: bensonhan
email: bensonjaminhan@gmail.com
role: participant
session: summer-17
---
```

Note: To add a profile image, navigate back to root directory and add your picture (`~.jpg` only) to the `images` folder. Then write the name of the file in the picture field. If you don't want to provide a profile picture, there will be a default picture displayed. 

And that's it! Everything past the three dashes `---` is completely up to you! You can write whatever you like and it will show up on the website. To style your content you can use markdown or HTML, depending on what you're most comfortable with. 

[This](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet) is a great resource for markdown.

To see what you're page looks like make sure to serve up the website using localhost and navigate to your page! In case you forgot the command is...

```
jekyll serve --baseurl "" --port 4000
```

## Pushing to live
When you're happy with the way your page looks it's time to push the changes to live! To do this we'll want to use the following commands:

```
git add -A
git commit -am "Write the changes you made here!"
git pull upstream master
git push
```

In between the pull and push commands some errors might pop up. Don't worry! This is one of the most important parts of the process. If another contributor made a change to the repository while you were and there were conflicts this is where that gets sorted out. Follow the instructions to find which file the conflicts were in and fix them how you see fit. Then use the `git commit` command once more and you should be good to push! The final step to make your changes live on the website will be to make a pull request on the [DResSUP repository](https://github.com/dressupucla/dressupucla.github.io) to pull your changes. If there are no conflicts and everything looks good Dawn will merge the request and your page will be added!
