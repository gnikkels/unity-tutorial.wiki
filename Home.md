# Introduction
Past Reality is a Virtual Reality game that takes the user on a fictional interactive reality-based journey through the past of Utrecht.
This game is not finished and the only environment and story added are based around Janskerkhof.
If you would like to contribute to adding functionality or new environments this tutorial will get you up to speed with setting up the project.
This tutorial is meant for people who have no experience in game development and/or virtual reality and want to get started with some development tools themselves.


## 0 Prerequisites

* Windows 10 is recommended to use with this tutorial, there is no guarantee this will work with other operating systems like Mac OS X or Linux.
* A Utrecht University Gitlab account, any UU student from the Faculty of Science should have such an account. If you are not, you should consult your instructor for other possible solutions.
* Some experience with 3D software is recommended but not required.

_Note: You do not need to have a virtual reality headset to contribute, but it will be easier to test implementations with a virtual reality headset. Currently Past Reality only work with headsets that support SteamVR._


## 1 Installing Unity
Past Reality is built with Unity3D, a game engine that allows developers to create virtual reality applications.
To open Past Reality you need to install **Unity 2019.3.1f1**, follow these steps to do so:

![Download Hub](https://i.imgur.com/37vcZwv.png)

1. First you need to download the Unity Hub, this application allows you to download the right version of Unity and open the project. Visit the [Unity Hub download page](https://store.unity.com/download?ref=personal) to download and install the Unity Hub.
2. Save and open the downloaded file (UnityHubSetup.exe) to start the installation process.
3. Click on [this link](unityhub://2019.1.1f1/fef62e97e63b) after finishing the installation for the Unity Hub to install Unity 2019.3.1f1, the right version for the the Unity3D game engine.

![Unity Install](https://i.imgur.com/VwgYRa4.png)

4. Unity Hub should open and you will get an install screen, you don't need to check any boxes just click install to start installing.

![Unity Finished](https://i.imgur.com/M2RTAz7.png)

5. After the installation is done you should have a item containing the Unity 2019.3.1f1 installation in the "Installs" tab in the Unity Hub.


## 2 SteamVR
Now that you've installed Unity we need something to take care of working with a VR headset. To do that you need to download SteamVR, a tool made by Valve to support a wide variety of VR headsets. This is what allows the player to look/move around in VR in Unity.

_Note: If you do not have a VR headset you can skip this parts, you will get some errors in Unity telling that you don't have a VR headset attached, but simply ignoring this error allows you to develop for VR without any issues._

![Download Steam](https://i.imgur.com/01DJWIV.png)

1. To download SteamVR you need Steam, which is usually a place you would download games, but it's the only place to download and run SteamVR from. Visit the [Steam download page](https://store.steampowered.com/about/) to download and install Steam.

![Create Account](https://i.imgur.com/5Zy75Xi.png)

2. Once Steam has been installed and opened up you need create a Steam account to continue. Follow the instructions to finish the account registration and log in with your information.

![Store](https://i.imgur.com/IdmfYrQ.png)

3. When you've logged in go to the "STORE" tab on the top left of the Steam window.

![Store Search](https://i.imgur.com/kh6BSmX.png)

4. On the store page search for "SteamVR" and click on the SteamVR result.

![Play SteamVR](https://i.imgur.com/brCZL5k.png)

5. Scroll down a bit until you see the green "Play Game" button and click it to start downloading SteamVR and follow the installation instructions.

![Downloading](https://i.imgur.com/l1jyDcA.png)

6. Down at the middle bottom of the Steam window you will see a "DOWNLOADING" text string, when you click on this it will take you to your current downloads.

![DownloadingSteamVR](https://i.imgur.com/c8RhYty.png)

7. Here you will see your current download progress for SteamVR and once it's done downloading you are done with the VR setup!


## 3 Start developing
To start developing for VR you could either create your own project from scratch and mess around with some samples in VR that can help you get started, or download the Past Reality project and open that to start contributing to the project.

1. To create your own project from scratch follow the instructions on the [new project Wiki page](Create-a-new-project).
2. To download and open Past Reality follow the instructions on the [Past Reality Wiki page](Past-Reality).


## 4 Further reading
Now that you are set up and ready to contribute, you can learn more using the following resources:
* [Unity Learn - Beginners guide provided by Unity](https://learn.unity.com/)
* [SteamVR plugin tutorials by Valve](https://valvesoftware.github.io/steamvr_unity_plugin/tutorials/intro.html)
* [Guide to using the SteamVR input system](https://medium.com/@sarthakghosh/a-complete-guide-to-the-steamvr-2-0-input-system-in-unity-380e3b1b3311)
