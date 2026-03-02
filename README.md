> **Solar Edition (SE):** Unofficial guild build for Solar.
> This fork exists so Solar members can use the latest changes immediately (upstream PR is open).

## Download (recommended)
- ✅ **Get the ready-to-run ZIP from this fork’s Releases:** https://github.com/omitsch/f_tool_amenti/releases  
  *(Do not use “Source code (zip)” for installation.)*

## Upstream / Credits
- **Upstream project (Amenti):** https://github.com/lucaw9/f_tool_amenti/  
- **Original 1.0 base (Garu):** https://github.com/davidgaroro/ftool-by-garu  

This is a tool made with [AutoIt] that automates the keystroke for the game FlyFF inspired by Ftool Extended 0.9a.
Development: original 1.0 by Garu, later development by Amenti, Solar Edition changes maintained in this fork.

[AutoIt]: https://www.autoitscript.com/

<p align="center">
    <img src="https://github.com/lucaw9/f_tool_amenti/blob/master/ftool_preview.png">
</p>

## Features (Upstream)
### Features added since 1.0
- Press multiple keys for multiple windows at once
- Save window position
- Intervals in milliseconds
- Dark theme
- Active spammers marked in green
- Ingame skill icons to identify spammers

### Features added in 2.0
- Tabs can have individual amounts of spammers and pressers
- Settings to modify tabs and window name
- Character names instead of window names

### 2.1
- Added horizontal orientation. Adjustable in settings

### 2.2
- Added hotkeys: Use SHIFT + specified key to activate a spammer

### 2.3
- Added adjustable Rows: spammers/pressers in any grid now possible instead of just vertical/horizontal
- minor bugfixes (lists not sorted alphabetically anymore, "-" instead of " " for no f-key, new default windowname)

### 2.5
- Added features to presser:
	- Added hotkeys: same functionality as for spammer
	- Added icon: same functionality as for spammer
	- Added ability to set a skill bar to return to: set as fourth parameter in list entry. Caution: Every entry needs 4 parameters now! You need to add ",-" to all existing entries.
- Added ability to rename a spammer or presser by clicking on the label above their start/press button

### 2.6
- Hotkey base key can now be changed seperately for spammers and pressers in settings
- Improved performance for hotkeys
- Fixed window position for key prompts

### 2.7
- Added setting for key input loop time: Less time equals faster reaction of the tool but more cpu usage. Default: 100 ms

### 2.8 / 2.8.1
- Added sounds for spammer start and stop and presser
- Enable and configure them in settings
- Add your own soundfiles in Sounds folder
- 2.8.1 Bugfix: Sound was playing even when sounds were disabled

---

## Solar Edition (SE) Changelog
### 2.8.2 SE
- QoL changes for keyboards with additional keys (e.g. Logitech G-keys / F13+)
	- Basekey is now optional — set it to `-` to use single-key hotkeys
	- F13–F24 are displayed correctly (instead of `??`)
	- Hotkey field width adjusted to fit longer key names (e.g. F10, F13)
- Hotkey capture improved: after assigning a hotkey, the tool waits until the key is released to prevent accidental immediate activation

## 2.9.0 SE
- Added global "Stop All" hotkey (default: "PAUSE") to stop all active spammers at once (with feedback sound/beep).
- Mouse side buttons (M4/M5) can now be assigned as hotkeys.
- Binaries (Spammer/Presser) rebuilt from source (x86) due to Microsoft Defender false positives.

---

## How to compile 
### Install AutoIt
Download and install the AutoIt last version from website:\
[https://www.autoitscript.com/site/autoit/downloads/](https://www.autoitscript.com/site/autoit/downloads/)

### Compile scripts
[https://www.autoitscript.com/autoit3/docs/intro/compiler.htm](https://www.autoitscript.com/autoit3/docs/intro/compiler.htm)\
To compile the program and make it work you have to compile these three files:
 - FTool.au3
 - /Subfiles/Spammer.au3
 - /Subfiles/Presser.au3

## Built With
AutoIt v3.3.18.0

---

## License
[MIT](./LICENSE) &copy; davidgaroro
