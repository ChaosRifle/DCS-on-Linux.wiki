# Welcome to the DCS-on-Linux wiki!
Join the [matrix](https://matrix.to/#/#dcs-on-linux:matrix.org) server for more help!

## Contents
### Select an installation method:
* [Lutris](https://github.com/ChaosRifle/DCS-on-Linux/wiki/Installation#lutris)
* [Wine](https://github.com/ChaosRifle/DCS-on-Linux/wiki/Installation#wine)
* [Steam](https://github.com/ChaosRifle/DCS-on-Linux/wiki/Installation#steam)

### Troubleshooting
* [Troubleshooting home](https://github.com/ChaosRifle/DCS-on-Linux/wiki/Troubleshooting)
* [lutris](https://github.com/ChaosRifle/DCS-on-Linux/wiki/Troubleshooting#lutris-install-issues)
* [steam](https://github.com/ChaosRifle/DCS-on-Linux/wiki/Troubleshooting#steam-install-issues)
* [wine](https://github.com/ChaosRifle/DCS-on-Linux/wiki/Troubleshooting#wine-install-issues)
* [headtracking](https://github.com/ChaosRifle/DCS-on-Linux/wiki/Troubleshooting#headtracking-issues)
* [Archive](https://github.com/ChaosRifle/DCS-on-Linux/wiki/Troubleshooting-archive) (all believed-to-be outdated advice archived, just in case)


## News
### Game Updates
> none

### General News
> none

### AMD News

> [!caution]
> (date unknown) **screen flashes black every couple of frames**
> This is a known problem with RDNA3 based AMD GPUs. It can be fixed by adding ``RADV_DEBUG=llvm`` to your launch parameters.

### Nvidia News

> [!caution]
> (date unknown) **vram exhaustion issues causing severe FPS drops**
> - there is no known fix for the exhaustion issues, as DCS doesn't respect requests to limit VRAM properly. 
> - mitigation is possible by lowering VRAM requirements with inferior textures. 