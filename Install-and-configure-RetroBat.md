
### Tutorial: Installation and configuration for Retrobat (from 2.1)

Author: Lorenzolamas

#### Prerequisites:

If you are under Windows 7, Powershell is not necessarily installed base, you will need to download and install it, it is available here: https://github.com/PowerShell/PowerShell/releases/tag/v6.2.2 (PowerShell-6.2.2-win-x64 or x86.msi)

#### 1) To start, you need to download the installation file retrobat-v2.1.zip in the download section.

![image](https://www.retrobat.ovh/img_tuto_2.1/1.png)

#### 2) You must extract it on your hard disk (with Winrar for example).

![image](https://www.retrobat.ovh/img_tuto_2.1/2.png)

#### 3) You should have this result:

![image](https://www.retrobat.ovh/img_tuto_2.1/2b.png)

If you want, you can delete the retrobat-v2.1.zip file. Then go to the RetroBat folder.

#### 4) Double-click on the setup.bat file (or right click "open")

![image](https://www.retrobat.ovh/img_tuto_2.1/3.png)

#### 5) A window terminal like the one below opens and checks what's already installed and asks if you want to proceed with the installation.

Type "y" and enter and download will start.

![image](https://www.retrobat.ovh/img_tuto_2.1/4.png)

#### 6) The download starts and depending on your connection, it will take longer or shorter ...

Retrobat will download if necessary, 7zip, EmulationStation, Retroarch and a selection of Retroarch core (see list below).

![image](https://www.retrobat.ovh/img_tuto_2.1/4.png)

#### 7) At the end of downloading for each of these components, a window like the one below will open: (if it's not the case, select the window and press a key on your keyboard (Space or Enter for example), it should restart Installation).

![image](https://www.retrobat.ovh/img_tuto_2.1/6.png)

#### 8) At the end of the installation, you should have this result:

![image](https://www.retrobat.ovh/img_tuto_2.1/7.png)

You can finally exit the installation by pressing the "Q" key on your keyboard.

But you can if you wish, download additional themes, by selecting the option "(2) --Setup softwares".

Then select the option "(4) - Install EmulationStation Themes".

![image](https://www.retrobat.ovh/img_tuto_2.1/7b.png)

And you can download 2 additional themes 100% compatible with RetroBat:

![image](https://www.retrobat.ovh/img_tuto_2.1/7c.png)

#### 9) Then go to the "emulators" folder

![image](https://www.retrobat.ovh/img_tuto_2.1/8.png)

Here is the list of files for Retroarch and the "standalone" emulators (ie which work without Retroarch) is displayed.
Note that OpenBor is not an emulator but a "Beat Them Up" type game engine (to make game like Final Fight, Double Dragon ...)

![image](https://www.retrobat.ovh/img_tuto_2.1/9.png)
 
In each emulator folder is an info.txt file that tells you where to download the emulator and in which folder it should be installed.

For example, on the image below, in the "applewin" folder (it is an Apple II emulator) it is specified that the emulator must be downloaded from the site https://github.com/AppleWin/AppleWin/releases

And that the files of this emulator must be placed in the folder ..\emulators\applewin (ie in the same folder where the info.txt file is located).

![image](https://www.retrobat.ovh/img_tuto_2.1/10.png)

#### 10) Then go to the "bios" folder

![image](https://www.retrobat.ovh/img_tuto_2.1/11.png)

In this "bios" folder there is an bios.txt file listing the bios files needed for each emulators to be putted in this folder.

![image](https://www.retrobat.ovh/img_tuto_2.1/12.png)

#### 11) Then go to the "configs" folder

![image](https://www.retrobat.ovh/img_tuto_2.1/13.png)

A file named "emulationstation.cfg" is present in this folder, open it.

![image](https://www.retrobat.ovh/img_tuto_2.1/14.png)

You can edit this file like this:

- If you want to switch to windowed mode you can adjust the resolution (in bold):

es_resolution_width=**1920**

es_resolution_height=**1080**

- If you want to run Retrobat in full screen or in window mode. (yes or no):

es_is_fullscreen=**no**

- If you want to activate a video intro before running EmulationStation (yes or no):

play_splash_video=**no**

If yes, you must change "no" by "yes" and name your video file in mp4 format "splashscreen.mp4"

This file must be placed in the "video" folder located in: %setup_dir%\emulationstation\.emulationstation\video

-If you want to activate autorun of the joytokey software (yes or no).
Joytokey must be installed in the folder \ RetroBat \ system \ joytokey
U an info.txt file in this folder will tell you what to do.

![image](https://www.retrobat.ovh/img_tuto_2.1/15.png)
 
#### 12) Go back to the RetroBat folder, and run the retro.bat file

EmulationStation launches:

![image](https://www.retrobat.ovh/img_tuto_2.1/16.png)

To navigate in EmulationStation using the keyboard, use the arrow keys and the following:

- Main Menu: Enter key
- Validate: X
- Return: Z

Press Enter to access the configuration menu of your controller (s) (Pad or stick arcade ...)

![image](https://www.retrobat.ovh/img_tuto_2.1/20b.png)
 
#### 13) Return to the system selection interface:

![image](https://www.retrobat.ovh/img_tuto_2.1/21.png)

Select Retrobat, as above, and validate (X on the keyboard) and you will access this menu:

![image](https://www.retrobat.ovh/img_tuto_2.1/22.png)

Select "RETROARCH (MULTICORES EMULATOR)" and you should access the RetroArch interface
(Retroarch is an interface which manages several emulators (more than one 100ene) via "Cores")
 
To move around in Retroarch using the keyboard, you must use the arrow keys, the Enter key to validate and the Clear key to go back.
The F4 key to exit Retroarch and return to EmulationStation.

But maybe your controller isn't too exotic, and is automatically configured by Retroarch, so you don't need to change anything.

If you need to make some modification, go to "Settings" then "Inputs"

![image](https://www.retrobat.ovh/img_tuto_2.1/25.png)

In the line "Maximum number of users" select the number of gamepad you plan to use, here 2.

![image](https://www.retrobat.ovh/img_tuto_2.1/26.png)

Then quit Retroarch with the "F4" key

Then launch the Retroarch interface again:

![image](https://www.retrobat.ovh/img_tuto_2.1/22.png)

Go back to "Settings" then "Entries"

Then at the bottom you will have access to a menu which will allow you to configure your controllers:

![image](https://www.retrobat.ovh/img_tuto_2.1/27.png)

If your controllers are already recognized by Retroarch, you will have nothing, or not much to configure in this menu.

![image](https://www.retrobat.ovh/img_tuto_2.1/28.png)

#### 14) Here is the list of Retroarch cores preinstalled during the installation of RetroBat:

![image](https://www.retrobat.ovh/img_tuto_2.1/cores.png)

You can add or update cores by going to the "Online update" menu:

![image](https://www.retrobat.ovh/img_tuto_2.1/29.png)

Then "Update cores" and "Update installed cores".

![image](https://www.retrobat.ovh/img_tuto_2.1/30.png)

And finally F4 to quit Retroarch, and again F4 to quit EmulationStation and return to Windows.

#### 15) To add roms and games, you must access the "roms" folder and place the files in the corresponding folders:
For example, Sega Game Gear roms in the "gamegear" folder, Nintendo Game Boy roms in the "gb" folder or "gb2players" if it is a Game Boy game playable for 2 etc ...

![image](https://www.retrobat.ovh/img_tuto_2.1/roms.png)

Then relaunch Retro.bat, and your added roms and games should be selectable and playable if you're not using old dumps.

Good game !

##### Usefull links:
- Details of the controls in EmulationStation and Retroarch: https://github.com/kaylh/RetroBat/wiki/Default-Inputs
- Configuration of the splashscreen: https://github.com/kaylh/RetroBat/wiki/Enable-video-splash