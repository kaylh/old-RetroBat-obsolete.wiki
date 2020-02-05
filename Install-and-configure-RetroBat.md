
### Tutorial: Installation and configuration of Retrobat (from 2.1)

Author: Lorenzolamas

#### Prerequisites:

If you are under Windows 7, Powershell is not necessarily installed, you may need to download and install it, it is available here: https://github.com/PowerShell/PowerShell/releases/tag/v6.2.2 (PowerShell-6.2.2-win-x64 or x86.msi)

#### 1) First, you need to download the installation archive in the download section.

![image](https://www.retrobat.ovh/img_tuto_2.1/1.png)

#### 2) Extract it on your hard disk (with Winrar for example).

![image](https://www.retrobat.ovh/img_tuto_2.1/2.png)

#### 3) After extraction, you should see this:

![image](https://www.retrobat.ovh/img_tuto_2.1/2b.png)

If you want, you can delete the installation archive file remaining. Then go to the RetroBat folder.

#### 4) Double-click on the setup.bat file (or right click "open")

![image](https://www.retrobat.ovh/img_tuto_2.1/3.png)

#### 5) A window terminal like the one below opens and process to check what's installed then asks if you want to continue with the installation.

Type "y" and enter to start downloading required softwares.

![image](https://www.retrobat.ovh/img_tuto_2.1/4.png)

#### 6) The download starts and depending on how is your connection, it could take a moment to complete...

If necessary, Retrobat Setup download 7zip, EmulationStation, Retroarch and a selection of Retroarch core (see list below).

![image](https://www.retrobat.ovh/img_tuto_2.1/4.png)

#### 7) When downloading is completed for each of these components, a window such as the one below will open: (if it's not the case, select the terminal window and press any key on your keyboard (Space or Enter for example), it should wake up and continue the installation).

![image](https://www.retrobat.ovh/img_tuto_2.1/6.png)

#### 8) At the end of the installation, you should have this result:

![image](https://www.retrobat.ovh/img_tuto_2.1/7.png)

You can finally exit the installation by pressing the "Q" key on your keyboard.

But you can if you wish, download additional themes, by selecting the option "(2) --Setup softwares".

Then select the option "(4) - Install EmulationStation Themes".

![image](https://www.retrobat.ovh/img_tuto_2.1/7b.png)

Here you can download 2 additional themes 100% compatible with RetroBat:

![image](https://www.retrobat.ovh/img_tuto_2.1/7c.png)

#### 9) Now take a look on the "emulators" folder

![image](https://www.retrobat.ovh/img_tuto_2.1/8.png)

Here is the folders where files for RetroArch and "standalone" emulators (ie which work without Retroarch) need to be installed.
Note that OpenBor is not an emulator but a "Beat Them Up" type game engine (to make game like Final Fight, Double Dragon ...)

![image](https://www.retrobat.ovh/img_tuto_2.1/9.png)
 
In each emulator folder you find an info.txt file telling you where to download the emulator and what folder to install it.
For example, on the image below in the "applewin" folder (it is an Apple II emulator) it's showed that the emulator need to be downloaded from the site https://github.com/AppleWin/AppleWin/releases and the files of this emulator must be placed in the folder `..\emulators\applewin` (in the same folder where the info.txt file is located).

![image](https://www.retrobat.ovh/img_tuto_2.1/10.png)

#### 10) Then go to the "bios" folder

![image](https://www.retrobat.ovh/img_tuto_2.1/11.png)

In the "bios" folder there is a bios.txt file listing bios needed for each emulators and where to put them.

![image](https://www.retrobat.ovh/img_tuto_2.1/12.png)

#### 11) Open the "configs" folder

![image](https://www.retrobat.ovh/img_tuto_2.1/13.png)

A file named "emulationstation.cfg" exist in this folder, please open it.

![image](https://www.retrobat.ovh/img_tuto_2.1/14.png)

You can edit this file like this:

- If you want to switch to windowed mode you can adjust the resolution by changing the number after "=":

```
es_resolution_width=1920
es_resolution_height=1080
```

- If you want to run Retrobat in full screen or in window mode. (yes or no):

```
es_is_fullscreen=no
```

- If you want to enable a video introduction before EmulationStation running (yes or no):

```
play_splash_video=**no**
```

You need change "no" by "yes" and name your video file in mp4 format like "splashscreen.mp4"

This file should be placed in the "video" folder, located in: `%setup_dir%\emulationstation\.emulationstation\video`

-If you want to enable joytokey software to run when you play a game, Joytokey need to be installed in the folder `%setup_dir%\system\joytokey`. The file info.txt in this folder will tell you what to do.

![image](https://www.retrobat.ovh/img_tuto_2.1/15.png)
 
#### 12) Go back to the RetroBat folder, and run the retro.bat file

![image](https://www.retrobat.ovh/img_tuto_2.1/16.png)

EmulationStation is running:

![image](https://www.retrobat.ovh/img_tuto_2.1/17.png)

To navigate in EmulationStation use keyboard with arrows and the following keys:

- Main Menu: Enter
- Validate: X
- Return: Z

Press Enter to access the settings for your controller (s) (Pad or stick arcade ...)

![image](https://www.retrobat.ovh/img_tuto_2.1/20b.png)
 
#### 13) Return to emulators section:

![image](https://www.retrobat.ovh/img_tuto_2.1/21.png)

Select RetroArch, as above, and validate (X on the keyboard) and you will go to this menu:

![image](https://www.retrobat.ovh/img_tuto_2.1/22.png)

Select "RETROARCH (MULTICORES EMULATOR)" and you will go to the RetroArch interface
(Retroarch is an interface to manage several emulators (more than 100s) via "Cores")
 
To navigate in Retroarch with the keyboard, use the arrow keys, Enter to validate and Backspace to go back or cancel. F4 to exit Retroarch and return to EmulationStation.

If your controller isn't too exotic, it should be automatically recognized and configured by Retroarch, so you don't need to change anything.

If you need to make some modifications, go to "Settings" then "Inputs":

![image](https://www.retrobat.ovh/img_tuto_2.1/25.png)

At "Maximum number of users" select the number of controllers you need to use, here 2.

![image](https://www.retrobat.ovh/img_tuto_2.1/26.png)

Then quit Retroarch with "F4". Launch Retroarch again:

![image](https://www.retrobat.ovh/img_tuto_2.1/22.png)

Go back to "Settings" then "Input"

Then at the bottom you will have access to a menu to configure your controllers:

![image](https://www.retrobat.ovh/img_tuto_2.1/27.png)

If your controllers are already recognized by Retroarch, you may have nothing to configure here.

![image](https://www.retrobat.ovh/img_tuto_2.1/28.png)

#### 14) Here is the list of Retroarch cores already installed while you setup RetroBat:

![image](https://www.retrobat.ovh/img_tuto_2.1/cores.png)

You can add or update cores by going to the "Online update" menu:

![image](https://www.retrobat.ovh/img_tuto_2.1/29.png)

Then "Update cores" and "Update installed cores".

![image](https://www.retrobat.ovh/img_tuto_2.1/30.png)

And finally, press F4 to quit Retroarch, and F4 agin to exit EmulationStation and return to Windows.

#### 15) To add roms and games, access the "roms" folder and place the files in relating folders:
For example, Sega Game Gear roms in the "gamegear" folder, Nintendo Game Boy roms in the "gb" folder or "gb2players" if it is a Game Boy game playable for 2..

![image](https://www.retrobat.ovh/img_tuto_2.1/roms.png)

Then launch again Retro.bat, and you should be able to select and play your added roms and games, if you're not using old dumps.

Good game !

##### Usefull links:
- Details for the default inputs in EmulationStation and Retroarch:
https://github.com/kaylh/RetroBat/wiki/Default-Inputs

- Configuration of the video intro: 
https://github.com/kaylh/RetroBat/wiki/Enable-video-splash