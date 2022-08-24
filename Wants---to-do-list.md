# Project Janitor
As of v1.0 the installer creates a [TMP Files] and [Final Builds] folder. After a build is complete, I want to look into creating a cleanup file that would do the following tasks:
- auto run "virtual /r" and get a requirements build
- move any exe files out of [Final Build] to the project's root folder
- Remove [Env], [Final Build], and [TMP Files] folders
- delete code_check.bat, Create_EXE.bat, Mods_to_Pip.bat, ReadME - VirEnv.txt, and Virtual.bat

All that should remain is the original [Project].py and the exe

***
# Better Demo
I would love to have a more interactive demo made for this program, one where you get to have an HP and Mana read out and can either defend or attack Mr. McCluck. The trick will be whether or not I can write this mini game and still have the end product small enough to be uploaded here

***
# Program Icon
While running this program in its native python allows for the icon to appear in the upper left corner, converting it to an EXE has somehow lost that. Researching why.

***
# Optimization
See how much faster this program will run with Pypy and Numba, perhaps add that to the Create EXE function