ADB - short for Android Debug Bridge - is a utility which we use to interact with your emulator. By default, the bot assumes the ADB port to be `5555`, a generally agreed upon standard. Depending on your emulator having multiple instances or not, this may change.

You can configure the ADB port in the `alune-output/config.yml` file that's generated during the first run of the bot.

# Platform Tools
If you can not figure out what your ADB port is, download Android Studio's [SDK Platform-Tools](https://developer.android.com/tools/releases/platform-tools) for your operating system.

## Windows
After downloading and extracting platform-tools, create a new file called `devices.bat` in the platform-tools folder (where the `adb.exe` is).  
Right-click the `devices.bat` file and select `Edit`. In the editor that opens, put the following in the file:
```
adb.exe devices
pause
```
Save the file, then execute it. A terminal window should open, listing all your current ADB devices.  
If the list is empty, check that ADB is enabled in your emulator.  
If you think you did everything right, please get in touch with us through an [Issue](https://github.com/TeamFightTacticsBots/Alune/issues/new) and mention which emulator you are using.

## MacOS / Linux
After downloading and extracting platform-tools, create a new file called `devices.sh` in the platform-tools folder (where the `adb` file is).  
Edit the `devices.sh` file and put the following into the file:
```
./adb devices
read -n1 -r -p "Press any key to continue..." key
```
Save the file, then execute it (you may need to mark it as executable). A terminal window should open, listing all your current ADB devices.  
If the list is empty, check that ADB is enabled in your emulator.  
If you think you did everything right, please get in touch with us through an [Issue](https://github.com/TeamFightTacticsBots/Alune/issues/new) and mention which emulator you are using.