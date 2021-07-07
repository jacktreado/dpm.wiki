# Welcome to the Deformable Particle Model (DPM)

This is an object-oriented simulation framework to use the deformable particle model in a wide variety of contexts. The goal is to provide a fast "engine" ([src/dpm.h](https://github.com/jacktreado/dpm/blob/main/src/dpm.h)) that handles all of the normal molecular dynamics (MD) stuff (velocity-Verlet, FIRE energy minimization, linked-list neighbor checking, etc) so that *you* can implement protocols in your own class, or by adding to the classes that already exist. 

This is a work in progress, so please keep that in mind. This code is maintained by programmer-scientists, not scientist-programmers, so any and all suggestions, edits, issue flags, etc are welcome and vital. 

