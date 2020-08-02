#### For RetroBat v2.1 only

Edit **emulationstation.cfg** located in "configs" folder of your RetroBat installation.

You should see these two values:
```
play_splash_video=no
splashscreen_file=splashscreen.mp4
```

To enable video splash, type "yes" instead of "no" at "play_splash_video=" like this:
```
play_splash_video=yes
```
Then copy a video file with .mp4 extension in `%setup_dir%\emulationstation\.emulationstation\video`
The video file need to be named without space, like "splashscreen.mp4".

If your video is named differently, type its name like this:
```
splashscreen_file=VideoFileNameWithoutSpace.mp4
```
Then save your modifications.