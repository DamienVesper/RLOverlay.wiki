## Prerequisites

### BakkesMod
Download BakkesMod from [this location](https://github.com/bakkesmodorg/BakkesModInjectorCpp/releases/latest/download/BakkesModSetup.zip). Extract and install.

### Plugins
Open BakkesMod, and then go to `File -> Open BakkesMod folder`. Alternatively, this should be located at `%appdata%/bakkesmod/bakkesmod`.

Download the SOS plugin from [here](https://gitlab.com/-/project/16389912/uploads/f2d83448dde919235edced70f591baf6/SOS-Plugin-1.6.0.zip). Extract and copy contents to the BakkesMod folder (you can `Ctrl + A` and `Ctrl + V` the extracted contents).

Download the ButtonMash plugin from [here](https://gitlab.com/scallensc1/rocketsocket/-/raw/master/ButtonMash/ButtonMash.dll?ref_type=heads). Place this file in the `plugins` folder, located within the BakkesMod folder.

Go back a directory and open the `cfg` folder. Within it you will find a file labeled `plugins.cfg`. Open this in a text editor of choice (Notepad will work).

At the very bottom, add the following two lines:
```cfg
plugin load sos
plugin load buttonmash
```
Each entry should be on its own line. Save the file and exit.

Close BakkesMod via system tray menu, and relaunch it.
Once it has loaded, go ingame, press `F2` to open the BakkesMod overlay, and then go to `Plugins -> ButtonMash`. Configure it as I have shown [here](https://i.imgur.com/YFF1deL.png).

## Installing vBARL

### Setup

Install [VBARL](https://github.com/DamienVesper/RLOverlay) from [here](https://github.com/DamienVesper/RLOverlay/releases/download/v0.0.1/VBARL.v0.0.1.win.x86-64.zip).

Extract and open, there should be a file called `vBARL Setup.exe`. Run that.
When you want to use vBARL, always make sure Rocket League is running first. vBARL will force quit whenever RL is not running.

### OBS

vBARL expects a canvas resolution of 1920x1080 in OBS. Make sure your base canvas resolution is set to that, or items will be positioned incorrectly.
To include vBARL in your OBS overlay, add a Browser Source to your Game scene, set the width to 1920, height to 1080. This should also be your game resolution (via capture card or the Game Source, whichever you choose).

Set the URL to `https://vbarl.dv.bbyte.app` or `https://vbarl.dv.bbyte.app?ip=192.168.0.123`, if you are hosting RL on a different machine. 
Keep in mind the port (default `49522`)  will need to be allowed through the firewall of the machine, and potentially other network infrastructure depending on your setup.

### Automatic Scene Transitions

vBARL also comes with automatic OBS scene transition functionality. Should you choose to use it, make sure the automatic OBS scene transition is enabled in the vBARL app (under Display Settings), and that your game scene and post-game stats scene are labeled `RL (Game)` and `RL (Stats)`, respectively. The ability to set those names will be added as a configuration option in the future. ***Make sure you have set the "Page Permissions" setting in the Browser Source to Advanced access.***

### Postgame Stats
If you want to use the postgame stats menu, create another scene (labeled `RL (Stats)` if you want to automatically switch) and add a new Browser Source with the same 1920x1080 resolution, and URL at `https://vbarl.dv.bbyte.app/stats` or `https://vbarl.dv.bbyte.app/stats?ip=192.168.0.123` (as explained earlier).

# Finale

Try to keep the game focused when streaming to prevent frame drops.
Now you should be ready to go.