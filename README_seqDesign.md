# Program seqDesign

## Description

This program designs a number of homodimers of transmembrane helices given a specific backbone geometry. The program uses side chain rotamer optimization (using the BEBL conformer library, https://doi.org/10.1002/prot.24685) to identify multiple low energy sequences for the backbone (by default 5 different sequences).    
The optimization is based on the ΔE of binding between the monomeric helix and the dimeric configuration. During the sequence search the monomers are not explicitly modeled and instead their energy is estimated by using residue-dependent pre-calculated baseline energies. However, the final ΔE of a design is calculated from the energy of the dimer subtracted to the actual energy of the monomer. To obtain a large set of sequences that recapitulate the average composition of transmembrane domains, during the search, the program used an additional statistical term in the form of a sequence entropy based on how frequently each amino acid is found in a membrane protein (as in Liu et al. Genome Biology 2002, https://doi.org/10.1186/gb-2002-3-10-research0054).   
Finally, at the end of each design cycle, the program does a round of local backbone optimization for each sequence, with a Monte Carlo local search in backbone space (coupled to side chain optimization) to identify the best local backbone for the designed sequence.

The interhelical geometry of the designs are calculated using 4 different parameters:

- The `interhelical distance` (d), measured as the distance between the helical axes  
- The `crossing angle` (θ), measured as the dihedral angle between the helical axes  
- The `"Z-shift"` or `Z`, i.e., the position of the crossing point along the axis of each helix. The crossing point is also called the point of closest approach (PoCA) between the helical axis.  
- The `axial rotation`, or `ω`, which is the rotation of the helix along its axis.

Note that Z and ω are converted to a transformed coordinate system that uses the quadrant of four CA atoms at the helix-helix interface that surround the PoCA, labeled A-D in the following scheme.

         A      \<-- i  
 B              \<-- i+1

     . PoCA

        C       \<-- i+4  
D               \<-- i+5

The Z' coordinate goes in the direction that connects CA atoms D to B, corresponding primarily a. The ω' coordinate is along the axis that connects CA atoms D to C. For a complete definition of this coordinate system, see Fig. 1 and Fig. S1 in Mueller et al. PNAS https://doi.org/10.1073/pnas.1319944111

The distance and crossing angle are common to the two interacting helices.  The Z-shift and axial rotation of each helix are identical in a 2-fold symmetrical homodimer, for a total of 4 parameters (d, θ, Z', ω').

## Source location

The program source is located in the directory `myProgs/gloiseau/seqDesign.cpp`

## Compilation

From the `trunk` subdirectory, issue the command  
`$ make bin/seqDesign`

## Execution

$  bin/seqDesign \--configfile \<FILE.CONFIG\> 

- `FILE.CONFIG`: configuration file for a sequence design run  
  - An example can be found in trunk/config/seqDesign\_example.config

## Options (configuration file)

| Option | Description |  
|---|---|  
| configfile | configuration file to run the program |  
| runNumber | run number (or run name, it can be alphanumeric), used to name the output directory|  
| density | density from the geometryDensityFile |  
| interface | interfacial positions of the sequence as a 0 and 1 mask where 0 is non-interfacial and 1 is interfacial |  
| xShift | starting distance between the helices |  
| crossingAngle | starting crossing angle between the helices |  
| negAngle | flag to use a positive or negative crossing angle (true \= negative (left handed and gasRight), false \= positive (right handed)) |  
| axialRotation | starting axial rotation (ω) of the helices |  
| negRot | flag to use a positive or negative axial rotation |  
| zShift | starting Z shift of the helices |  
| verbose | flag to enable verbose output |  
| helicalAxis | helical axis of the starting structure |  
| topFile | topology file for the system |  
| parFile | parameter file for the system |  
| solvFile | implicit solvent file for the system |  
| rotLibFile | rotation library file for the system |  
| backboneCrd | coordinates of the backbone of a standard helix used to build the system |  
| hbondFile | hydrogen bond file for the system |  
| geometryDensityFile | geometry density file from the interhelicalCoordinates outputs |  
| selfEnergyFile | baseline self energy file |  
| pairEnergyFile | baseline pair energy file |  
| seqEntropyFile | sequence entropy file containing values for each residue entropic contribution in membrane proteins |  
| thread | thread for where to place the helices on the backboneCrd (default 23\) |  
| getGeoFromPDBData | flag to get geometry from the geometryDensityFile |  
| weight\_seqEntropy | weight for sequence entropy term (default 10\) |  
| backboneAA | backbone amino acid to design on (default L \= polyleucine backbone) |  
| backboneLength | backbone length (default 21\) |  
| linkInterfacialPositions | flag to link the interfacial positions (true \= same rotamer for interfacial positions on each helix, false \= different rotamers and longer execution time) |  
| useAlaAtTermini | flag to use alanine at the termini to prevent clashes that affect the structure (default false) |  
| MCCycles | number of Monte Carlo cycles |  
| MCMaxRejects | maximum number of rejected moves before stopping |  
| MCStartTemp | starting temperature for Monte Carlo |  
| MCEndTemp | ending temperature for Monte Carlo |  
| MCCurve | cooling curve for Monte Carlo |  
| MCResetTemp | temperature to reset to after a certain number of cycles |  
| MCResetCycles | number of cycles to do after resetting temperature |  
| backboneSearchCycles | number of attempts to apply backbone conformational search for a better solution (lower energy)|  
| seed | random seed for Monte Carlo simulations |  
| useTimeBasedSeed | flag for using a time based seed |  
| greedyCycles | number of greedy optimization cycles |  
| backboneMCCycles | number of Monte Carlo cycles for backbone optimization |  
| backboneMCMaxRejects | maximum number of rejected moves for backbone optimization before stopping |  
| backboneMCStartTemp | starting temperature for backbone optimization Monte Carlo |  
| backboneMCEndTemp | ending temperature for backbone optimization Monte Carlo |  
| backboneMCCurve | cooling curve for backbone optimization Monte Carlo |  
| backboneConvergedSteps | number of steps for backbone optimization convergence |  
| backboneConvergedE | energy for backbone optimization convergence |  
| SL | rotamer library level |  
| SLInterface | rotamer library level for interfacial positions |  
| runDEESingles | flag to run DEE singles |  
| runDEEPairs | flag to run DEE pairs |  
| runSCMF | flag to run SCMF |  
| useBaseline | flag to use baseline |  
| useSasa | flag to use SASA |  
| Ids | list of amino acids to allow at the interface |  
| deltaZ | maximum value for z shift during backbone optimization |  
| deltaAx | maximum value for axial rotation during backbone optimization |  
| deltaCross | maximum value for crossing angle during backbone optimization |  
| deltaX | maximum value for x shift during backbone optimization |  
| decreaseMoveSize | flag to incrementally decrease the move size during monte carlo backbone optimization |  
| numRepacks | number of repacking iterations during backbone optimization |  
| getRandomAxRotAndZShift | flag to get random axial rotation and z shift during backbone optimization |  
| sasaRepackLevel | if deciding interface by residue burial, rotamer level for SASA calculation before sequence search |  
| interfaceLevel | if deciding interface by residue burial, max level of SASA burial to designate as interfacial |  
| energyTermList | list of energy terms to include in the optimization |  
| getRandomAxRotAndZShift | flag to instead use a randomized axial rotation and z shift (default false) |

## Output

The program will create the following files:

- bbRepack\_\<N\>.out: each file is the output summary for design sequence N, with N being a serial number starting at 0  
- errors.out: error output file  
- rerun.config: configuration file to repeat this run  
- summary.out: summarized run detail of program run times (contains SCMF initial energies and Monte Carlo Sequence Searches)  
- \<ID\>\_\<N\>.pdb: final output pdb of sequence N, where ID is the name of the design run (option runNumber in the config file  
- seqSearch\_\<N\>.pdb: pdb of design N after the sequence optimization but before the final backbone optimization  
- x\#\_cross\#\_ax\#\_z\#\_vdW\#.pdb: initial starting geometry pdb file; \# correspond to values for each geometric term and vdW (for example, x7.3\_cross-38.4258\_ax83.9549\_z2.009\_vdW7.200408.pdb)  
- energyFile.csv: output file containing energetics, geometries, and useful values for each sequence acquired during the run 

### energyFile.csv fields:

This file contains energetics and geometric values obtained for each sequence acquired during the design run.  
| Column Name | Content |  
|---|---|  
| Sequence | output sequence |  
| RotamerValues | rotamer level for each residue (0-total number SASARepackLevels) |  
| Interface | Mask of the interfacial positions with 1 indicating an interfacial position, 0 for non-interface |  
| InterfaceSequence | Mask of amino acids in sequence that are interfacial residues, \- for non-interface |  
| Seed | seed used for this run (defaults to random seed) |  
| Density | density of the starting point from kernel density estimation of OPM pdbs (Figure 1; designFiles/2021\_10\_11\_geometryDensityFile.txt) |  
| Baseline | summation of estimated monomer energy for the sequence (computed by averaging 10000s of random sequences and averaging energetic contribution for each AA residue; baseline values found in designFiles directory) |  
| Dimer | dimer energy of the sequence |  
| Dimerw/Baseline | dimer energy minus baseline |  
| HBONDDimer | hydrogen bond energy of the dimer |  
| HBONDMonomer | hydrogen bond energy of the monomer |  
| HBOND\_Optimize | hydrogen bond energy of the optimized structure |  
| HBOND\_PreOptimize | hydrogen bond energy of the unoptimized structure |  
| IMM1REFDimer | IMM1 reference dimer energy |  
| IMM1REFMonomer | IMM1 reference monomer energy |  
| IMM1REF\_Optimize | IMM1 reference energy of the optimized structure |  
| IMM1REF\_PreOptimize | IMM1 reference energy of the unoptimized structure |  
| IMM1Dimer | IMM1 dimer energy |  
| IMM1Monomer | IMM1 monomer energy |  
| IMM1\_Optimize | IMM1 energy of the optimized structure |  
| IMM1\_PreOptimize | IMM1 energy of the unoptimized structure |  
| Monomer | monomer energy |  
| MonomerSasa | monomer solvent accessible surface area |  
| OptimizeSasa | optimized solvent accessible surface area |  
| PreBBOptimizeSasa | solvent accessible surface area of unoptimized structure |  
| SequenceEntropy | estimated entropy of the interface sequence occuring in nature using given AAs converted to a Shannon entropy term (calculations and equations on lines 668-687, 3485-3551 in seqDesign.cpp) |  
| SequenceProbability | estimated probability of the interface sequence occurring in nature using given AAs |  
| Total | total energy of the sequence (dimer \+ monomer) |  
| TotalPreOptimize | total energy of the sequence (dimer \+ monomer) for the unoptimized structure |  
| Totalw/Entropy | total energy of the sequence (dimer \+ monomer) \+ sequence entropy |  
| VDWDimer | van der Waals energy of the dimer |  
| VDWMonomer | van der Waals energy of the monomer |  
| VDW\_Optimize | van der Waals energy of the optimized structure |  
| VDW\_PreOptimize | van der Waals energy of the unoptimized structure |  
| acceptCycleNumber | number of accepted cycles |  
| acceptTemp | temperature of accepted states |  
| end\_axialRotation | axial rotation (ω) of the final structure|  
| end\_axialRotationPrime | axial rotation (ω') of the final structure |  
| end\_crossingAngle | crossing angle (θ) of the final structure |  
| end\_xShift | interhelical distance (d) of the final structure (also called x-shift) |  
| end\_zShift | axial displacement of the crossing point (Z) of the final structure (also called Z-shift) |  
| end\_zShiftPrime | axial displacement of the crossing point (Z') of the final structure |  
| firstRepackEnergy | energy of the first repacking |  
| preOptimizeEnergy | energy of the unoptimized structure |  
| preOptimize\_axialRotation | axial rotation (ω) of the unoptimized structure |  
| preOptimize\_axialRotationPrime | axial rotation (ω') of the unoptimized structure |  
| preOptimize\_crossingAngle | crossing angle (θ) of the unoptimized structure |  
| preOptimize\_xShift | interhelical distance (d) of the unoptimized structure |  
| preOptimize\_zShift | axial displacement of the crossing point (Z) of the unoptimized structure |  
| preOptimize\_zShiftPrime | axial displacement of the crossing point (Z') of the unoptimized structure |  
| preRepackTotal | total energy of the unoptimized structure (dimer \+ monomer) |  
| replicateNumber | replicate number of the run (sequence \#) |  
| start\_axialRotation | axial rotation (ω) of the starting structure |  
| start\_axialRotationPrime | axial rotation (ω') of the starting structure |  
| start\_crossingAngle | crossing angle (θ) of the starting structure |  
| start\_xShift | interhelical distance (d) of the starting structure |  
| start\_zShift | axial displacement of the crossing point (Z) of the starting structure |  
| start\_zShiftPrime | axial displacement of the crossing point (Z') of the starting structure |

# Example run

An example of the output of a run is provided in the directory `examples/seqDesign_example/`

To rerun the example cd to that directory and use the command to analyze file 6fmx.pdb:  
`$ seqDesign --config seqDesign_example.config`

The "runNumber" variable (ID) in the configuration file is set to "test", the run output will be in a new directory "design\_test" (the output directory is design\_\<ID\>).

The directory `design_test_example` contains the output of a test run with the `seqDesign_example.config` configuration file:

$ ls \-l design\_test\_example/  
total 364  
\-rw-r--r-- 1 user user 42298 Aug 12 09:12 bbRepack\_0.out  
\-rw-r--r-- 1 user user 38891 Aug 12 09:53 bbRepack\_1.out  
\-rw-r--r-- 1 user user  1941 Aug 12 09:53 energyFile.csv  
\-rw-r--r-- 1 user user     0 Aug 12 08:23 errors.out  
\-rw-r--r-- 1 user user  3283 Aug 12 08:23 rerun.config  
\-rw-r--r-- 1 user user 54356 Aug 12 08:51 seqSearch\_0.pdb  
\-rw-r--r-- 1 user user 56410 Aug 12 09:26 seqSearch\_1.pdb  
\-rw-r--r-- 1 user user  4447 Aug 12 09:53 summary.out  
\-rw-r--r-- 1 user user 54356 Aug 12 09:12 test\_example\_0.pdb  
\-rw-r--r-- 1 user user 56410 Aug 12 09:53 test\_example\_1.pdb  
\-rw-r--r-- 1 user user 40452 Aug 12 08:23 x7.3\_cross-38.4258\_ax83.9549\_z2.009\_vdW7.288042.pdb

