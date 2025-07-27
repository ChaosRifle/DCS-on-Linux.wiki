# Select an installation method
- [Lutris](https://github.com/ChaosRifle/DCS-on-Linux/wiki/Installation/#Lutris) [ recommended ]
- [Wine](https://github.com/ChaosRifle/DCS-on-Linux/wiki/Installation/#Wine) [ placeholder ]
- [Steam](https://github.com/ChaosRifle/DCS-on-Linux/wiki/Installation/#Steam) [ placeholder ]




# Lutris
- 1: we ***must*** select a lutris default runner before installation. Open 'Lutris Settings' [1] > 'preferences' [2] > 'Runners' [3] > 'Wine Options' [4] > set 'wine version' to a [known working runner](https://github.com/ChaosRifle/DCS-on-Linux/wiki/Troubleshooting#known-working-runners) [5] > 'save' [6]. Unfortunately, the YAML lutris uses will not allow us to define versions that are not in the API (or on your machine), so you must do this to ensure a functional version is used. Lutris needs to add more, and relevant, runners to wine in their API.
<img alt="image" src="https://github.com/user-attachments/assets/763eef37-5260-4f92-98a9-1deb5c9406e8" />

> [!note]
> - If you do not have runners you like, use [Proton Plus](https://github.com/Vysp3r/protonplus) to manage runners easily.
> - Alternatively, drop runners in ```~/.local/share/lutris/runners/``` if you know what you are doing

- 2: by website or lutris app, browse for add a game, 'DCS World', then select the '```wine``` **SA-OB (DoL)**' version and press install. 
<img alt="image" src="https://github.com/user-attachments/assets/8892d8e7-169c-4ae6-b16e-fb2474cfb302" />

- 3: set your path here in the lutris menu, and absolutely nowhere else. DCS installer will ask if you want to change it later, you will leave the value as default.
<img alt="image" src="https://github.com/user-attachments/assets/85ab9027-ec4f-4738-8063-4e04500553c1" />

> [!caution]
> set your install path in the lutris window. DO NOT CHANGE THE PATH in the dcs installer window, leave that default!

- 4: follow installer prompts carefully if any are presented

> [!note]
> If the game is not launching to main menu now, check your runner from step 1, or proceed to [Troubleshooting](https://github.com/ChaosRifle/DCS-on-Linux/wiki/Troubleshooting)

- 5: close your game client if you tested it, and go to [Finalizing install](https://github.com/ChaosRifle/DCS-on-Linux/wiki/Installation/#finalizing-install), you are now nearly done!




# Wine
> [!note]
> this segment is incomplete

- X: go to [Finalizing install](https://github.com/ChaosRifle/DCS-on-Linux/wiki/Installation/#finalizing-install), you are now nearly done!




# Steam
> [!note]
> this segment is incomplete

#### choose an install method:
- [standalone via steam](https://github.com/ChaosRifle/DCS-on-Linux/wiki/Installation/#standalone-via-steam-add-non-steam-game) (add non-steam game)
- [dcs world steam edition](https://github.com/ChaosRifle/DCS-on-Linux/wiki/Installation/#dcs-world-steam-edition-the-actual-steam-game) (the actual steam game)



## standalone via steam (add non-steam game)
> [!note]
> this segment is a stub, less support is offered for this method, and it is far more manually involved than other methods. please only choose this if you are okay with this, as support for this method is limited

- 1: manually download the game installer
- 2: in steam, click 'Add a Game' in the bottom left corner > 'Add non-steam game' > select your installer.exe. use a [known working runner](https://github.com/ChaosRifle/DCS-on-Linux/wiki/Troubleshooting#known-working-runners)
- 3: once it is done install, close it.
- 4: run [protontricks](https://github.com/Matoking/protontricks) to install ``d3dcompiler_47.dll`` to the prefix, or copy one from a windows box manually (vm's work for this)
- 5: in steam, set the working directory to the ``bin`` folder and edit the exe to use dcs.exe over dcs_updater.exe

> [!important]
> you must wrap both paths in double quotes, as they contain spaces

- 6: set your launch argument to ``WINE_SIMULATE_WRITECOPY=1 WINEDLLOVERRIDES='wbemprox=n' %command%``. Check [here](https://github.com/ChaosRifle/DCS-on-Linux/wiki/Troubleshooting/_edit#current-required-launch-arguments) for the latest info.
- 7: optionally repeat the add steam game and point it to the dcs_updater.exe with argument ``update``, and again for argument ``repair``
- 8: optionally disable the launcher with flag ``--no-launcher`` or an options.lua that has the setting disabled, if you dislike or have issues with the launcher opening correctly
- 9: go to [Finalizing install](https://github.com/ChaosRifle/DCS-on-Linux/wiki/Installation/#finalizing-install), you are now nearly done!



## dcs world steam edition (the actual steam game)
> [!important]
> (date unknown) **Opentrack requires the game be installed to your home-folder drive**
> - opentrack proton appid hooking only works on the home-folder drive. it does **not** check other drives with steam app-manifests.

- X: go to [Finalizing install](https://github.com/ChaosRifle/DCS-on-Linux/wiki/Installation/#finalizing-install), you are now nearly done!




# Finalizing install
(highly recommended but not technically required to run the game)
#### contents:
- [Mod Manager](https://github.com/ChaosRifle/DCS-on-Linux/wiki/Installation/#mod-manager)
- [Fixer scripts](https://github.com/ChaosRifle/DCS-on-Linux/wiki/Installation/#Fixer-scripts)
- [SRS](https://github.com/ChaosRifle/DCS-on-Linux/wiki/Installation/#srs)
- [Headtracking](https://github.com/ChaosRifle/DCS-on-Linux/wiki/Installation/#Headtracking)
- [UDEV rules](https://github.com/ChaosRifle/DCS-on-Linux/wiki/Installation/#UDEV-rules)

> [!caution]
> - It is ***highly*** recommended you use a mod manager if you will be modding the game ***at all***, due to both core DCS, and linux case-folding, issues. This is more serious than on windows - I(Chaos) would not recommend modding the game in any way, even saved-games, without a mod manager due to these problems. In some cases, troubleshooting can become near impossible.
> - Use of a mod manager will aid in installing other software, such as SRS hooks, make running of tools more convenient / easier to remember, and allow a clean install for each update to mitigate issues of DCS when patched.


## Mod Manager
> [!note]
> this segment is incomplete

We recommend [Limo](https://github.com/limo-app/limo/wiki). The flatpak will work just fine.


## Fixer scripts
> [!note]
> if you would like to know more about the scripts, they have documentation inside them. Best practice is to read scripts you download before executing them.

- 1: Under this repo's /tools folder, you will find the above scripts/fonts. download them or git clone the repo
- 2: ***edit the scripts*** to use your game paths
- 3: if using a tool like [Limo](https://github.com/limo-app/limo), you may opt to add these scripts to your App > tools section to make remembering/launching them easier
- 4: run ``texturefixer.sh`` This breaks texture [IC](https://github.com/ChaosRifle/DCS-on-Linux/wiki/Terminology#ic-integrity-check) when flying those aircraft.
- 5: AH-64 users: rename the included font file to ``seguisym.ttf`` or grab a copy of the real font from a windows VM or machine in ``C:/Windows/Fonts``
- 6: AH-64 users: install the font file
> [!note]
> **you must run the texture fixer every time you update/repair the game**


## SRS
> [!warning]
> SRS v2.1.1.0 is the latest working verion on linux (hotfix required for the dotnet8 rework changes). 

> [!important]
> to get SRS to run, Wine-GE-8.26 is known to work extremely reliably. Versions 9.x and 10.x have been very problematic for many users
- 1: download SRS's installer.exe from the SRS [releases](https://github.com/ciribob/DCS-SimpleRadioStandalone/releases)
- 2: choose to either use lutris to install it (remembering to set lutris' default wine runner), or wine standalone, and run the installer like normal
- 3: use the readme from srs to manually craft the hooks, or, download the 'srs-hooks' folder from this repo
> [!note]
> use of a custom export.lua file will be overwritten by this. if you use a custom one, put those changes into this scripts/export.lua file now
- 4: install the hook files to your DCS 'saved games' folder
> [!caution]
> manual installation (no mod manager) is NOT recommended due to casefolding issues, and the rare dcs oddity. Please use a mod manager.


## Headtracking
#### Choose your headtracker:
- [opentrack linux](https://github.com/ChaosRifle/DCS-on-Linux/wiki/Installation/#opentrack-linux)
- [opentrack windows](https://github.com/ChaosRifle/DCS-on-Linux/wiki/Installation/#opentrack-windows-inside-dcs-prefix) inside dcs prefix
- [linuxtrack](https://github.com/ChaosRifle/DCS-on-Linux/wiki/Installation/#linuxtrack)
- other: the star-citizen Linux User Group maintains an excellent wiki on headtrackers, more info can be found on their wiki, [here](https://github.com/starcitizen-lug/knowledge-base/wiki/Head-Tracking)

### opentrack linux
> [!note]
> this segment is incomplete

#### choose your runner type:
- [wine](https://github.com/ChaosRifle/DCS-on-Linux/wiki/Installation#wine-runner) runner
- [umu](https://github.com/ChaosRifle/DCS-on-Linux/wiki/Installation#umu-proton-runner) runner
- [steam](https://github.com/ChaosRifle/DCS-on-Linux/wiki/Installation#steam-runner) runner

#### wine runner
[you are now done with headtracking, handy link to next section](https://github.com/ChaosRifle/DCS-on-Linux/wiki/Installation#udev-rules)

#### [umu](https://github.com/ChaosRifle/DCS-on-Linux/wiki/Terminology#umu-standalone-proton) proton runner
[you are now done with headtracking, handy link to next section](https://github.com/ChaosRifle/DCS-on-Linux/wiki/Installation#udev-rules)

#### steam runner
select the proton version used

[you are now done with headtracking, handy link to next section](https://github.com/ChaosRifle/DCS-on-Linux/wiki/Installation#udev-rules)

### opentrack windows inside dcs prefix
> [!note]
> this segment is incomplete

[you are now done with headtracking, handy link to next section](https://github.com/ChaosRifle/DCS-on-Linux/wiki/Installation#udev-rules)

### linuxtrack
> [!note]
> this segment is incomplete

[you are now done with headtracking, handy link to next section](https://github.com/ChaosRifle/DCS-on-Linux/wiki/Installation#udev-rules)


## UDEV rules
> [!note]
> this segment is incomplete

# You are now done, enjoy your flights! You may opt to check out [Optional Extras](https://github.com/ChaosRifle/DCS-on-Linux/wiki/Installation/#optional-extras)




# Optional Extras
#### contents:
- [Voice activation](https://github.com/ChaosRifle/DCS-on-Linux/wiki/Installation/#voice-activation)
- [joystick utilities](https://github.com/ChaosRifle/DCS-on-Linux/wiki/Installation/#joystick-utilities)
- [VR](https://github.com/ChaosRifle/DCS-on-Linux/wiki/Installation/#vr)

## Voice Activation
> [!note]
> this segment is incomplete

## Joystick Utilities
> [!note]
> this segment is incomplete

## VR
> [!note]
> this segment is incomplete