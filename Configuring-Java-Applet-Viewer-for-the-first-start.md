 
Configuring Java Applet Viewer for the first start
======
At the moment there is no automatic setup that does all the work for you. You will need to do some work manually. This page will try to help you configure Java Applet Viewer for the first start until there is an easy solution, like maybe a batch script of sorts.

##### Table of contents
|       |
| ------------- |
| [Start/Table of contents](#configuring-java-applet-viewer-for-the-first-start)      |
| [Supported Windows versions](#supported-windows-versions)      |
| [Required software](#required-software)      |
| [Configure Java](#configure-java) |
| [Internet Explorer & Internet Options](#internet-explorer--internet-options) |
| [Finish](#finish) |

## Supported Windows versions
List of Windows versions supported by Java Applet Viewer:
- Windows 10 & 11
- Windows 8 & 8.1
- Windows 7
- Windows Server 2008 R2 and later
- Windows Vista (100% support is not guaranteed)
- Windows XP SP2 + SP3 (100% support is not guaranteed)
- Windows Server 2003 SP1 + SP2 and Windows Server 2008 R1 (100% support is not guaranteed)

Below I'm gonna also mention Windows versions that may work with Java Applet Viewer with some kernel modifications (like [KernelEx](http://kernelex.sourceforge.net)) and hackery. Help & support from me on these versions will not be provided.
- Windows XP No SP + SP1
- Windows Server 2003 No SP
- Windows Millenium Edition
- Windows 2000
- Windows 98SE

And, of course, the unreleased Windows versions are also not supported.
## Required software
In order to run Java Applet Viewer you need:
- [Microsoft .NET Framework 3.0 (or later)](https://www.microsoft.com/en-us/download/details.aspx?id=3005 "Download")
- [Any update of Java 8](https://www.oracle.com/java/technologies/downloads/#jre8 "Download")

**Important:** Java 9 and later will not work; Java 7 and earlier may cause some problems.

## Configure Java
**After you've installed all the software listed [here](#required-software "Required software"), you need to do some extra configurations to Java.**

#### Step 1:
First, open up an build-in in Windows search engine, write in "Configure Java" and open the first result, or go to your Java version's root directory, then go to the `bin` folder and open the `javacpl.exe` file.

You should then see a window that looks like this:

<img src="https://user-images.githubusercontent.com/48454166/185512374-2972964f-b67f-4500-83fa-4039c0f45be3.png" width="480">

ㅤ

#### Step 2:
Then, go to the `Security` tab and you will need to set these settings:
- Make sure to check the `Enable Java content for browser and Web Start applications` checkbox.
- Make the `High` radio button selected in `Security level for applications not on the Exception Site list`
- In the `Exception Site List`, click the `Edit Site List...` button, then click `Add` and write in `file:/`. Click `Add` again and this time write in `file:\`, press then `OK`. You may need to add websites to there later if you're gonna run applets hosted on the web than locally. 

Finalised settings should look something like this:

<img src="https://user-images.githubusercontent.com/48454166/185514110-69c69343-ebfa-4b47-95c2-b1e66051b521.png" width="480">

ㅤ


If everything seems to be alright, save your changes and then you've configured your Java to work with Java Applet Viewer! Not everything is ready yet so read more. Of course, there are some more optional settings to change in the Java Control Panel, like the `Java Console` or more, but they are not gonna get listed yet.

## Internet Explorer & Internet Options
Java Applet Viewer uses an (I believe) embedded on Windows hidden outdated version of Internet Explorer, as it supports Java applets and .NET's `WebBrowser` class uses it, so it was the easiest solution. So, in terms, Java Applet Viewer is actually an undercover web browser. Got too off-topic so let's get back on track.

You're going to need to modify Internet Explorer's settings by going to Control Panel `\Windows\system32\control.exe`, then selecting `Network & Internet`, and opening `Internet Options`. You should get a window that looks like this: (**warning! the following few screenshots have text in Polish inside them since my Windows 10 is in Polish language, this will be changed in the future!**)

<img src="https://user-images.githubusercontent.com/48454166/185516467-a166e98e-54f8-46d1-a511-8ab34bfcc01e.png" width="480">

ㅤ

Go to the `Security` tab, and you want to:
- Select the `Internet` icon and scroll the `Security level for this zone` scrollbar to `Medium`. This is how this should look:

<img src="https://user-images.githubusercontent.com/48454166/185517086-e2d4acf9-3e26-488e-9090-3e40d956a546.png" width="360">

ㅤ

- Select the `Local intranet` icon, then press the `Custom level...` button, you should then see a new window open. In the list of the newly opened window, search for `Scripting of Java applets` and underneath it, make sure the `Enable` radio button is selected. This is how this should look:

<img src="https://user-images.githubusercontent.com/48454166/185519407-d4d6d34d-1d86-4581-b0f5-b1e1eec8071e.png" width="480">

ㅤ

After all that work, you should be ready to launch Java Applet Viewer!

## Finish
After you've done all these steps, you should be able to properly run Java Applet Viewer! I recommend checking out the example applets that I coded for testing if Java Applet Viewer is working. Pressing the `Browse...` button should open an open file dialog with it's directory set to the folder with the examples. If it doesn't, then you can find them in the `examples` folder, located in the root directory of Java Applet Viewer.