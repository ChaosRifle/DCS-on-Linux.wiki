# DCS terms:
### IC (integrity check)
### ED (eagle dynamics, developer of the game)

# Linux terms:
### [case-folding (case-insensitivity for file systems)](https://github.com/ChaosRifle/DCS-on-Linux/wiki/Troubleshooting/#case-folding)
linux is case sensitive, while windows is case IN-sensitive. This means we can have file.txt and File.txt in the same folder, and this can cause bugs or crashes the moment you modify your game files. Windows games expect only one file of a given name to exist, however when you paste files in a directory, sometimes a user didnt use an identical capitalization. This results in you having file.txt and File.txt in the same folder. 
- Best case: the game loads only one and continues to work, however may have loaded the wrong file resulting in possible bugs. 
- Worst case: the game outright crashes now because it was returned both files, and did not know how to deal with that. 
See Troubleshooting for solutions.

# Limo terms:

# SRS terms:
### SRS (Simple Radio Standalone, by Ciribob)
# lutris terms

# Wine terms:

# Proton terms:
> [!note]
> proton **IS** wine, modified. everything from wine mirrored in proton. 
### UMU (standalone proton)