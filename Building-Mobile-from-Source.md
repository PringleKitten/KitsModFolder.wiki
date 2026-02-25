# Mobile Func Issues
The original creator of the mobile port hasn't worked on the Psych Mobile in a while and still has yet to give me exact details on what's wrong with mobile functions not working (The things that let you vibrate it and whatnot)

# Install Haxe 4.3.2
[Haxe Link](https://haxe.org/download/version/4.3.2/)

# Install Git
[Git Link](https://git-scm.com/downloads/)

# Install Android Studio
[Android Studio Link](https://developer.android.com/studio)

Click the button "Download Android Studio (some name here)"

# Install Java 17
[Java 17 from adoptium](https://adoptium.net/temurin/releases/?version=17&os=any&arch=any)

Scroll Down and Select your OS (This will be based on Windows)

Install it for only yourself!!

# Install "SDK Platform-tools", "SDK Build-Tools" and "API 30"
Launch Android Studio

On the Welcome screen, click "More Actions" > "SDK Manager"

In the SDK Manager, under the "SDK Platforms" tab:

Check the box for Android 11.0 (R) - API Level 30

Switch to the SDK Tools tab:

Check Android SDK Platform-Tools

Check Android SDK Build-Tools

Click Apply > Wait for install/follow instructions > OK to finish.

# Install the Android NDK
Open Android Studio

On the Welcome screen, click "More Actions" > "SDK Manager"

Switch to the "SDK Tools" tab

Check "NDK (Side by side)"

Click "Apply" and wait for it to download

# Building
haxelib run lime setup android

## SDK Path: 
C:\Users\<YourUsername>\AppData\Local\Android\Sdk

## NDK Path:
C:\Users\<YourUsername>\AppData\Local\Android\Sdk\ndk\{version}

## Java JDK Path:
C:\Users\<YourUsername>\AppData\Local\Programs\Eclipse Adoptium\{version}

- or

C:\Program Files\Eclipse Adoptium\{version}

## Libraries
[Download](https://github.com/PringleKitten/MobileLibraries/archive/refs/heads/main.zip)

Extract the .haxelib folder into your FNF Source directory

# Don't use the setup folder ever

## Create the Build
Open a terminal in the entire game directory

Run "haxelib run lime build android"