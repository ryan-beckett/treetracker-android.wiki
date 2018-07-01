# Setting Up Android Studio

We'll be showing you how to setup Android Studio, however, feel free to use whatever IDE you like. Eclipse offers Android Development support via plugins as well. 

1. First, you need to fork the project to your GitHub. It's easy... See [forking a repo](https://help.github.com/articles/fork-a-repo/) for more details.

2. Download and install Android Studio from the [downloads](https://developer.android.com/studio/) page. Leave all the defaults selected when installing.

3. Upon the first launch, the IDE will present a project setup dialog. Choose "Check out Project from Version Control".

![Android Studio Project Setup](https://i2.wp.com/www.ioiobot.com/wp-content/uploads/2015/04/6-Andriod-Studio-Start-Up-Screen.jpg?fit=624%2C386)

4. Choose to clone a GitHub repository.

5. Since this is the first time you're connecting Android Studio to GitHub, you'll be prompted to enter your API token. You can either hit 'Create API Token', or go to your GitHub settings page, generate a new token, and paste it into the token field. If you generate a token from within the IDE, you'll be prompted for your account credentials. If you don't have a GitHub account, you'll need to create one. There's a 'Sign Up' link at the bottom of the dialog as well.

![Android Studio API Token](https://i.imgur.com/znjX7eh.jpg)

6. Once the IDE has connected successfully to your account, a dialog will appear to choose the repo to clone. Your repositories will appear in the drop-down menu. Select **your** TreeTracker fork (where the repo URL contains '../your-username/treetracker-android').

7. Android Studio will take a few minutes to clone the repo and attempt to build (i.e. re-sync) from Gradle. The build will generate an exception due to the missing Cloud Storage keys file. Create a file named '**treetracker.keys.properties**' in the root directory. Get the keys from someone in the Slack chat and paste them in the file.

![TreeTracker Keys Exception](https://i.imgur.com/NsUvnKN.png)

8. If you have the SDK installed, the following may not apply. Attempt to re-sync the project again (if it didn't happen automatically). This time the following error will appear. Click the "Install missing platforms(s) and sync project" link. When the installation is done, the project will re-build automatically.

![Missing platform error](https://i.imgur.com/PZvc066.jpg)

9. If you have the build tools installed, the following may not apply. This time the following error will appear. Click the "Install Build Tools... " link.

![Build Tools](https://i.imgur.com/gyw034i.jpg)

10. Now, the project should sync without error!

11. Lastly, to maintain the coding style standards, go to File->Settings->Editor->Code Style->Java. Under the "Tabs and Indents" tab, ensure "Use tab character" is unselected.

# Launching the App

1. On the toolbar oriented in the upper-right hand corner of the IDE, press the green play button to launch the app.

![launch app](https://i.imgur.com/pbNaoJA.jpg)

2. On your first launch, the AVD dialog should appear with an empty set of available devices. You can connect your mobile device to your PC via USB or create a new virtual device. Select 'Create Virtual Device'.

![virtual device](https://i.imgur.com/D1vDsBg.png)

3. Select whatever device you want to use, but one that supports our API level. Select the System Image that corresponds with current API level (_API 25 as of 6/30/18_) being used in the project. You can check current the API level in **build.gradle**. Click the 'download' link next to the image. When the image is downloaded, you can proceed to the next dialog.

![system image](https://i.imgur.com/cat7nq1.png)

4. Lastly, verify the device details and click 'finish' to launch the app. If you need to change or remove a AVD, go to Tools->AVD Manager. 

# Bugs/Issues/Performance

1. **Note that** for the first launch, an error dialog may appear stating "Emulator: emulator: ERROR: Missing initial data partition file:". This is a known bug. After the first launch, it shouldn't appear again.

2. If the emulator keeps crashing you can try to always start the emulator via a cold boot. This setting is in the device settings in the AVD manager. This requires that you don't select 'Save snapshot... to boot faster' option when presented.

3. If the emulator **still** keeps crashing (and you have limited RAM), it helps to use [use HDD as RAM](https://stackoverflow.com/questions/47739661/android-studio-emulator-and-process-finished-with-exit-code-0). In fact, even if the emulator isn't crashing, this tactic may speed up the emulation.

# Making a contribution



