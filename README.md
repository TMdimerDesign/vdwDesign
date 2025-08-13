# Introduction

This repository contains the software used for the design of transmembrane helix dimers described in Loiseau and Senes BioRxiv https://doi.org/10.1101/2025.04.26.649789

# Installation instructions

The following installation and execution guide is based on a Ubuntu Linux 22.04 environment.

## Necessary external libraries

Install the boost regex and serialization libraries and the gsl library.  
`sudo apt install libboost-regex-dev`  
`sudo apt install libboost-serialization-devov`  
`sudo apt install libgsl-dev`

## Environmental variables

To be able to compile, add the following lines to the .bashrc file to accommodate file paths on your computer for the MSL environment variables.  
`export MSL_BOOST="T"`  
`export MSL_R="F"`  
`export MSL_GLPK="F"`  
`export MSL_EXTERNAL_LIB_DIR="/usr/lib/x86_64-linux-gnu/"`  
`export MSL_GSL="T"`  
`export MSL_EXTERNAL_INCLUDE_DIR="/usr/lib/x86_64-linux-gnu/"`

# Programs

- `interhelicalCoordinates`: a program that calculates the interhelical coordinates for all helical pairs found in the PBD of a membrane protein  
- `seqDesign`: a program that designs a transmembrane dimer based on a given interhelical geometry

See each corresponding README file for use and output of the above programs.

- `README_interhelicalCoordinates.md`  
- `README_seqDesign.md`

# Compilation

`make bin/interhelicalCoordinates bin/seqDesign`  
If the MSL library has not been compiled previously, the make command will also compile all necessary objects.  
