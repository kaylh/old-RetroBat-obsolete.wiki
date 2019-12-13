With a good text editor such as Notepad++, edit **emulationstation.cfg** located in the "configs" folder of your RetroBat installation.

You need to look at these three values:

```
es_resolution_width=1920
es_resolution_height=1080
es_is_fullscreen=yes
```

"es_resolution_width" represent the horizontal size.
"es_resolution_height" represent the vertical size.
"es_is_fullscreen" allow to define if EmulationStation run in fullscreen or in windowed mode.

For example, if your screen resolution is 1366x768, edit settings as follow:
```
es_resolution_width=1366
es_resolution_height=768
```
To have EmulationStation running in windowed mode:
```
es_is_fullscreen=no
```
Then save your modified settings.