# Select an installation method
- [Lutris](https://github.com/ChaosRifle/DCS-on-Linux/wiki/Installation/#Lutris) [ recommended ]
- [Wine](https://github.com/ChaosRifle/DCS-on-Linux/wiki/Installation/#Wine) [ placeholder ]
- [Steam](https://github.com/ChaosRifle/DCS-on-Linux/wiki/Installation/#Steam) [ placeholder ]


# Lutris
- 1: we ***must*** select a lutris default runner before installation. Open 'Lutris Settings' > 'Runners' > 'Wine Options', and then select a wine or proton version known to work. proton GE 9.27 or above is confirmed working, as is Proton Experimental. Unfortunately the YAML lutris uses will not allow us to define versions that are not in the API (or on your machine), so you must do this to ensure a reasonable version is used.
> [!note]
> - If you do not have runners you like, use [Proton Plus](https://github.com/Vysp3r/protonplus) to manage runners easily.
> - Alternatively, drop runners in ```~/.local/share/lutris/runners/``` if you know what you are doing
[todo, add image of buttons to click]
- 2: by website or lutris app, browse for add a game, 'DCS World', then select the '```wine``` **SA-OB (chaos)**' version and press install. read prompts carefully if presented, then continue here if successful.
> [!note]
> If this fails, check your runner from step 1, or proceed to [Troubleshooting](https://github.com/ChaosRifle/DCS-on-Linux/wiki/Troubleshooting)
- 3: go to [Finalizing install](https://github.com/ChaosRifle/DCS-on-Linux/wiki/Installation/#finalizing-install), you are now nearly done!

# Wine

# Steam
> [!important]
> (date unknown) **Opentrack requires the game be installed to your home-folder drive**
> - opentrack proton appid hooking only works on the home-folder drive. it does **not** check other drives with steam app-manifests.
> - if you intend to use opentrack, you **must** use your home folder drive with steam.


# Finalizing install (recommended but not required to run the game)
### contents:
- [Mod Manager](https://github.com/ChaosRifle/DCS-on-Linux/wiki/Installation/#mod-manager)
- [Fixer scripts](https://github.com/ChaosRifle/DCS-on-Linux/wiki/Installation/#Fixer-scripts)
- [SRS](https://github.com/ChaosRifle/DCS-on-Linux/wiki/Installation/#srs)
- [Headtracking](https://github.com/ChaosRifle/DCS-on-Linux/wiki/Installation/#Headtracking)
- [UDEV rules](https://github.com/ChaosRifle/DCS-on-Linux/wiki/Installation/#UDEV-rules)

> [!warning]
> - It is ***highly*** recommended you use a mod manager if you will be modding the game ***at all***, due to both core DCS, and linux case-folding, issues. This is more serious than on windows - I(Chaos) would not recommend modding the game in any way, even saved-games, without a mod manager due to these problems. In some cases, troubleshooting can become near impossible.
> - Use of a mod manager will aid in installing other software, such as SRS hooks, make running of tools more convenient / easier to remember, and allow a clean install for each update to mitigate issues of DCS when patched.

## Mod Manager
We recommend [Limo](https://github.com/limo-app/limo/wiki). The flatpak will work just fine.

## Fixer scripts
included in this repo's 'code' is a font and multiple shell scripts. These are used to repair errors made by [ED](https://github.com/ChaosRifle/DCS-on-Linux/wiki/Terminology#ed-eagle-dynamics-developer-of-the-game) when making the game, and general issues with shaders.

- texturefixer.sh repairs faulty textures. This must be done every time you update/repair the game -Dep: image magick
- deleteshaders.sh will delete your dcs shaders (not to be confused with shader cache on linux). [ED](https://github.com/ChaosRifle/DCS-on-Linux/wiki/Terminology#ed-eagle-dynamics-developer-of-the-game) recommends do this every patch, however most users do not. If you see something weird, try this
- 1: Under this repo's /tools folder, you will find the above scripts. You need download and edit these scripts to use your game paths. texturefixer will repair faulty texture files that use a 0-256 range, bringing them back to 255, by re-saving the files. This breaks texture [IC](https://github.com/ChaosRifle/DCS-on-Linux/wiki/Terminology#ic-integrity-check). 
- 2: if using a tool like Limo, you may opt to add these scripts to your App > tools section to make remembering/launching them easier.
> [!note]
> **you must run the texture fixer every time you update/repair the game, its work gets undone**

## SRS
> [!warning]
> SRS v2.1.1.0 is the latest working verion on linux (hotfix required for the dotnet8 rework). to get SRS to run, use its own prefix of wine, version Wine-GE-8.26 is known to work extremely reliably. Versions 9.x and 10.x have been problematic for many users.


## Headtracking

## UDEV rules


## You are now done, enjoy your flights! You may opt to check out [Optional Extras](https://github.com/ChaosRifle/DCS-on-Linux/wiki/Installation/#optional-extras)

# Optional Extras
### contents:
- Voice activation
- joystick utilities


## Voice Activation

## Joystick Utilities