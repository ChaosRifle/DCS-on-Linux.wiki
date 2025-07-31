# Live chat [matrix](https://matrix.to/#/#dcs-on-linux:matrix.org) community for any and all questions
# Lutris install issues
> [!important]
> #### (date unknown) **lutris fails to launch game after install**
> - unchecking "install files now" during the installation process will require you to manually run the updater, because the lutris installer we provide uses dcs.exe instead of dcs_updater.exe, and while we do provide an alternate-launch config for updating, if the main exe is not there, lutris will never offer the alternate exe's. 
> - To fix this: click DCS World in Lutris > up arrow to the right of the wine icon > "run EXE inside Wine prefix" > Choose the DCS_updater.exe in the game directory
> <img width="285" height="208" alt="image" src="https://github.com/user-attachments/assets/934fb4bc-166b-473c-b02c-beea9830f731" />

# Wine install issues

# Steam install issues
> [!important]
> #### (date unknown) **Opentrack requires the game be installed to your home-folder drive**
> - opentrack proton appid hooking only works on the home-folder drive. it does **not** check other drives with steam app-manifests.
> - if you intend to use opentrack, you **must** use your home folder drive with steam.

# Headtracking issues

# SRS issues

# Linux issues
> [!important]
> #### (1970/01/01) **[case-folding](https://github.com/ChaosRifle/DCS-on-Linux/wiki/Terminology#case-folding-case-insensitivity-for-file-systems)**
> - use of a mod manager or case-folding filesystem/directory can help avoid crashes and bugs when you modify your files. Troubleshooting this is next to impossible, so preventative action like use of a mod manager or specialized filesystem is critical. 
> - this can cause bugs or crashes the moment you modify your game files. Windows games expect only one file of a given name to exist, however when you paste files in a directory, sometimes a user didnt use an identical capitalization. This means the game gets both, and can run the wrong file, or, crash. 

# DCS issues
## recent news/issues
## known issues
> [!important]
> #### (2024/07/12) **game launches to a black window**
> - this is the launcher, it doesn't render properly. use launch parameter '--no-launcher' or an options.lua 

> [!important]
> #### (date unknown) **puffy non-continuous contrails and smoke trails**
> - Currently unfixable, however there is a lead on starting opentrack in the same prefix, first, somehow fixing it, but turning the entire game green. Investigation required. Current work to resolve this [here](https://github.com/doitsujin/dxvk/issues/4327#issuecomment-3109439142).

> [!important]
> #### (2024/05/21) **jester ui and other heatblur functions are broken (hbui.exe)**
> - this all uses a separate .exe running an overlay, see [currently required launch args](https://github.com/ChaosRifle/DCS-on-Linux/wiki/Troubleshooting#current-required-launch-arguments).

# troubleshooting steps
#### known working runners:
#### Lutris / Wine
- Proton 9.27 GE
#### Steam
- Proton Expirimental

#### current required launch arguments
- ``WINE_SIMULATE_WRITECOPY=1`` for F4's hbui.exe to work correctly
- ``WINEDLLOVERRIDES='wbemprox=n'`` for .. some reason. If you remember, ping chaos or open a PR.

## troubleshooting resources
### a list of all the recommended information currently available (@ me or make a PR if you find something useful!)
If something is missing, it is probably deliberately left out.
- Budderpards [guide](https://github.com/budderpard/DCS_Standalone_on_linux/tree/master?tab=readme-ov-file)
- live chat [matrix](https://matrix.to/#/#dcs-on-linux:matrix.org) community if this page or the above guide does not work
- Deleterium's [updated](https://github.com/deleterium/dcs_on_linux) version of zoq2's guide

old resources that contain older, less useful, or duplicate information, but may be of use for extended troubleshooting in edge cases.
- hoggit [wiki](https://wiki.hoggitworld.com/view/DCS_on_linux)
- proton [issues](https://github.com/ValveSoftware/Proton/issues/1722) if you are in a pinch, a pain to search but occasionally useful