## 1 Install Git
Git is program that is used to track changes made to any kind of project, it is mostly used for projects involving code. It solves the issue of keeping track of conflicts that are the result of concurrent changes to the project. Using Git might look intimidating if you are not used to programming, but there are only a few instructions you need to follow to download and contribute to the project. Git comes with a text based interface that will be used in this tutorial, there are lots of different more conventional Git applications that use [graphical interfaces](https://git-scm.com/downloads/guis), but the text based interface is always the same.

1. Go to the [Git download page](https://git-scm.com/download/win) and you should start a download for the installer.

![Git Options](https://i.imgur.com/m5MFYCT.png)

2. When installing make sure you select the "Git Bash Here" and "Git LFS (Large File Support)" option in the components section.

![Git Editor](https://i.imgur.com/vOqfU8V.png)

3. After that select an editor, if you don't know what this is I suggest selecting "Nano".
4. For the next sections you need to select the default options. On the first section that is "Git from the command line and also from 3rd-party software", then "Use OpenSSL library", then "Checkout Windows-style, commit Unix-style line endings", then "Use MinTTY".

![Git Extra](https://i.imgur.com/P3T20W9.png)

5. On the section containing extra options make sure to select "Enable symbolic links", and leave the other options selected.

6. Continue installing and when it is finished you don't need to open anything.


## 2 Create a fork of the project
To contribute to the project you need to make your own version of the project on Gitlab, this is called forking and allows you to make changes to the project without changing the main project. We do this to prevent unintended being made to the main project.

![Fork](https://i.imgur.com/snw5hH4.png)

1. Go to the [Past Reality project page](https://git.science.uu.nl/living-pasts-vr/past-reality) (if you get asked to log in, make sure to log in with your Solis-ID) and click on "Fork" in the top right corner.

![Namespace](https://i.imgur.com/PMP2AFg.png)

2. If you get asked to select a namespace make sure you select your own name to create a fork under your own name (in my case "Nikkels,G. (Gijs)").

![Copy Clone Link](https://i.imgur.com/ovls8tS.png)

3. When the fork has been created you should be on the Gitlab page of your own fork (you can check in the top of your browser if it contains your name, in my case "https://git.science.uu.nl/g.nikkels/past-reality"). On that page you should see a "Clone" button and when you click on that you can copy the "Clone with HTTPS" URL using the "Copy URL" button. Make sure to save this somewhere, we're going to need it in the next section.


## 3 Download the project
Now we're going to use Git to download the project source.

![Project Folder](https://i.imgur.com/Mas4rJU.png)

1. First create a folder to contain your project folders, in my case I created `D:\Projects\Living-Pasts-VR\`, but any location would suffice like your Desktop or "My Documents".

![Open Git Bash](https://i.imgur.com/Eo1ulQe.png)

2. Then right-click on the empty space in that folder and click "Git Bash Here" to open Git.

![Git Bash](https://i.imgur.com/a28yz49.png)

3. A window should pop open like picture above, this is the Git Bash application. Here you can use Git to download the project source. To do that you need to type `git clone [URL]` where `[URL]` should be replaced, including the brackets, with your project URL you just saved. In my case "https://git.science.uu.nl/g.nikkels/past-reality.git" (without the quotation marks), so for me the full command would be `git clone https://git.science.uu.nl/g.nikkels/past-reality.git`. If you completed your command, hit enter and it should start downloading the project files.

_Note: Make sure not to turn off your computer or Git bash during the download or it with fail._

4. Once the download has finished you are able to explore the project hierarchy.


## 4 Opening the Unity project

![Add Project](https://i.imgur.com/iIC5WYi.png)

1. Open up Unity Hub and click the "Add" button in the "Projects" tab.

![Explore Project](https://i.imgur.com/WV3VafN.png)

2. This should prompt you with a windows explorer window, so navigate to your newly downloaded project folder in the folder you made for containing the projects (in my case `D:\Projects\Living-Pasts-VR\past-reality`) and select it.

![Open Project](https://i.imgur.com/v6CPFbU.png)

3. In the same "Projects" tab in the Unity Hub click on the newly added project to open it. This might take some time to import all the project assets.


## 5 The project

![Project Layout](https://i.imgur.com/WmeBCmC.png)

1. Once the project has been opened make sure to accept any pop ups that come up. Then, to explore the inner workings of the project, open the "Project" tab, then navigate to `Assets/JanskerkhofVR/Scenes` and open the "Main" scene.

![Scene Hierarchy](https://i.imgur.com/RigXsjl.png)

2. Then when the Scene has been opened look at the "Hierarchy" tab. Here you can find the objects that populate the scenes and are contain the code for the inner workings.

- The objects called 1000, 1200, 1700, 1900 are the different timelines of Janskerkhof. In the game you can create portals to go to the next or previous timeline.
- The "GameController" object contains all the objects that control the events within the game such as creating portals, moving stones to build the church, starting the storm, and teleporting to the plane.

3. Go to [further reading](Home/#4-further-reading) to learn more about Unity and VR development.


## 6 Uploading your changes
Once you've mastered the ropes of the Unity game engine and created some of your own awesome features you can upload them back to your own fork of the project. The following instructions explain how:

![Git Project](https://i.imgur.com/YYPgYKu.png)

1. Navigate to your project folder in windows explorer, then right-click on the empty space in the folder and click "Git Bash Here" to open Git Bash.

2. When the Git Bash window has opened you need to type `git add .` and press enter to start tracking all your changes.

3. Once that has completed you need to type `git commit -m "[message]"` where `[message]` should be replaced, including brackets excluding quotation marks, by single sentence describing your changes. Then press enter to start the commit command.

4. Then you should type `git push origin master` to upload your changes with your message to the fork on Gitlab.

That's it, good luck!
