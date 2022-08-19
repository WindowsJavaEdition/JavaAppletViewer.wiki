 
Configuring Java Applet Viewer for the first start
======
At the moment there is no automatic setup that does all the work for you. You will need to do some work manually. This page will try to help you configure Java Applet Viewer for the first start until there is an easy solution, like maybe a batch script of sorts.

##### Table of contents
|       |
| ------------- |
| [Start/Table of contents](#configuring-java-applet-viewer-for-the-first-start)      |
| [Required software](#required-software)      |
| [Configure Java](#configure-java) |
| [Internet Explorer & Internet Options](#internet-explorer--internet-options) |

## Required software
In order to run Java Applet Viewer you need:
- [Microsoft .NET Framework 3.0 (or later)](https://www.microsoft.com/en-us/download/details.aspx?id=3005 "Download")
- [Any update of Java 8](https://www.oracle.com/java/technologies/downloads/#jre8 "Download")

**Important:** Java 9 and later will not work; Java 7 and earlier may cause some problems.

## Configure Java
**After you've installed all the software listed [here](#required-software "Required software"), you need to do some extra configurations to Java.**

**Step 1:** First, open up an build-in in Windows search engine, write in "Configure Java" and open the first result, or go to your Java version's root directory, then go to the `bin` folder and open the `javacpl.exe` file.

You should then see a window that looks like this:

<img src="https://user-images.githubusercontent.com/48454166/185512374-2972964f-b67f-4500-83fa-4039c0f45be3.png" width="480">

ㅤ

**Step 2:** Then, go to the `Security` tab and you will need to set these settings:
- Make sure to check the `Enable Java content for browser and Web Start applications` checkbox.
- Make the `High` radio button selected in `Security level for applications not on the Exception Site list`
- In the `Exception Site List`, click the `Edit Site List...` button, then click `Add` and write in `file:/`. Click `Add` again and this time write in `file:\`, press then `OK`. You may need to add websites to there later if you're gonna run applets hosted on the web than locally. 

Finalised settings should look something like this:

<img src="https://user-images.githubusercontent.com/48454166/185514110-69c69343-ebfa-4b47-95c2-b1e66051b521.png" width="480">

ㅤ


If everything seems to be alright, then you've configured your Java to work with Java Applet Viewer! Not everything is ready yet so read more. Of course, there are some more optional settings to change in the Java Control Panel, like the `Java Console` or more, but they are not gonna get listed yet.

## Internet Explorer & Internet Options
W.I.P