# Program interhelicalCoordinates

## Description

This program takes a PDB file of a membrane protein as input (membrane aligned, a from the OPM database) and calculates the geometry of interaction of each helical pair. This program was used to create the interhelical geometry density landscape displayed in Fig. 1b in Loiseau and Senes BioRxiv https://doi.org/10.1101/2025.04.26.649789.   
The program identifies all transmembrane helical segments that are relatively straight (no kinks or breaks). It then calculates the best fit of these helices to a canonical alpha-helix. Then it looks for all interacting pairs of helices and it calculates the geometry of the interactions of each pair based on the idealized geometry.    
In order for the program to recognize the transmembrane segments, the PDB files need to be oriented in the membrane. Oriented PDB files can be downloaded from the OPM database (https://opm.phar.umich.edu/).  
The individual helix parameters are calculated with the HELANAL algorithm https:/doi.org/10.1080/07391102.2000.10506570 

The interhelical geometry is calculated using 6 different parameters:

- The `interhelical distance` (d), measured as the distance between the helical axes  
- The `crossing angle` (θ), measured as the dihedral angle between the helical axes  
- The `"Z-shift"` or `Z` on each helix, i.e., the position of the crossing point along the axis of each helix. The crossing point is also called the point of closest approach (PoCA) between the helical axis.  
- The `axial rotation`, or `ω`, in each helix, which is the rotation of the helix along its axis.

Note that Z and ω are converted to a transformed coordinate system that uses the quadrant of four CA atoms at the helix-helix interface that surround the PoCA, labeled A-D in the following scheme.

         A      \<-- i  
 B              \<-- i+1

     . PoCA

        C       \<-- i+4  
D               \<-- i+5

The Z' coordinate goes in the direction that connects CA atoms D to B, corresponding primarily a. The ω' coordinate is along the axis that connects CA atoms D to C. For a complete definition of this coordinate system, see Fig. 1 and Fig. S1 in Mueller et al. PNAS https://doi.org/10.1073/pnas.1319944111

The distance and crossing angle are common to the two interacting helices.  The Z-shift and axial rotation are independent values on each helix, for a total of 6 parameters (d, θ, Z'1, ω'1, Z'2, ω'2).

## Source location

The program source is located in the directory `myProgs/gloiseau/interhelicalCoordinates.cpp`

## Compilation

From the main directory, issue the command  
`make bin/interhelicalCoordinates`

## Execution

`interhelicalCoordinates <FILE.PDB> --outputdir <OUTPUT DIRECTORY>`

- `FILE.PDB`: name of the OPM PDB file  
- `OUTPUT DIRECTORY`: name of the desired directory for the output files, typically the name of the PDB file

## Output

The program will create the following files:

- pairReport.csv: a CSV file containing a list of all interacting helical pairs between the original helices  
- pairGeometryReport.csv:   
- proteinReport.csv:  
- segmentReport.csv:  
- helix\_\<NNN\>.pdb: pdb file of helix NNN  
- pair\_\<NNN\>-\<MMM\>.pdb: pdb file containing pdbs of helices NNN and MMM  
- fit\_\<NNN\>-\<MMM\>.pdb: pdb file containing canonical helical fits of helices NNN and MMM  
- rerun\_conf.txt: configuration file to rerun this program

NNN and MMM are the serial numbers of each identified helical segment, starting from 000\.

### pairReport.csv fields

This CSV file contains a list of all interacting helical pairs and their geometry of interaction calculated on the original helices (as opposed to fit of the helices to standardized helices, as in the next file).  
| Column Name | Content |  
|---|---|  
| PDB Id | PDB identification name |  
| Segment 1 \# | Serial number of the helical segment in a chain (starting from 0\) for helix 1 in a pair |  
| Seg 1 Chain \# | Serial number of the protein chain (starting from 0 for chain A) for helix 1 in a pair |  
| Seg 1 Pos start \# | Start Residue number for helix 1 in a pair |  
| Seg 1 Pos end \# | End Residue number for helix 1 in a pair |  
| Seg 1 size | Length of helix 1 in a pair |  
| Seg 1 Pos start Id | Chain, Residue number and Amino Acid type of the start position of Helix 1 |  
| Seg 1 Pos end Id | Chain, Residue number and Amino Acid type of the end position of Helix 1 |  
| Segment 2 \# | Serial number of the protein chain (starting from 0 for chain A) for helix 2 in a pair |  
| Seg 2 Chain \# | Serial number of a protein chain (A, B, C) for helix 2 in a pair |  
| Seg 2 Pos start \# | Start Residue number for helix 2 in a pair |  
| Seg 2 Pos end \# | End Residue number for helix 2 in a pair |  
| Seg 2 size | Length of helix 2 in a pair |  
| Seg 2 Pos start Id | Chain, Residue number and Amino Acid type of the start position of Helix 2 |  
| Seg 2 Pos end Id | Chain, Residue number and Amino Acid type of the end position of Helix 2 |  
| Helanal 1 \# | Serial number of the 4 CA atoms used to calculate the local helical axis at the point of closest approach using the helanal algorithm. \#0 corresponds to the first 4 CA atoms. This is for helix \#1|  
| Helanal 2 \# | Serial number of the 4 CA atoms used to calculate the local helical axis of helix 2 |  
| Axial distance | Minimal distance between the helical axes at the points of closest approach. These may fall outside of the helical segments |  
| Local distance | Minimal distance between the helical axes when the points of closest approach are constrained to be within the helix |  
| Angle | Crossing angle for the two helices measured between the helical axes at the point of closest approach |

### pairGeometryReport.csv fields

This CSV file contains a list of all geometries of interaction calculated on standard helices that have been fitted to the original ones. This output file contains the same fields of pairReport.csv and the following additional fields.

The interhelical coordinates are provided as 

- a crossing angle, calculated between the helical axes  
- an interhelical distance, also calculated between the two helical axes, at the point of closest approach (PoCA)  
- a Z coordinate, corresponding to the position along the helical axis of the PoCA  
- a ω coordinate, corresponding to the rotation along the helical axis

| Column Name | Content |  
|---|---|   
| Has quadrant 1 | If PoCA in helix 1 of a pair falls within a quadrant (i.e., it is internal to the helix), the value is 1\.  Only in this case, the interhelical coordinates are provided in the next four fields. If the axis of helix 1 crosses the axis of helix 2 beyond the boundaries of helix 1, this field is 0 |  
| Z 1 | Z coordinate of helix 1 in the pair |  
| ω 1 | ω coordinate of helix 1 in the pair |  
| Z' 1 | Z' coordinate of helix 1 in the pair |  
| ω' 1 | ω' coordinate of helix 1 in the pair |  
| Quad start 1 \# | Serial number of the CA atoms where the quadrant begins in helix 1 (starting with 0, if it is the first CA in the helix)|  
| Quad end 1 \# | Serial number of the CA atoms where the quadrant begins in helix 1 (this is always start \# \+ 5\) |  
| Has quadrant 2 | Same as "Has quadrant 1" for helix 2 |  
| Z 2 | Z coordinate of helix 1 in the pair |  
| ω 2 | ω coordinate of helix 1 in the pair |  
| Z' 2 | Z' coordinate of helix 1 in the pair |  
| ω' 2 | ω' coordinate of helix 1 in the pair |  
| Quad start 2 \# | Serial number of the CA atoms where the quadrant begins in helix 1 (starting with 0, if it is the first CA in the helix) |  
| Quad end 2 \# | Serial number of the CA atoms where the quadrant begins in helix 1 (this is always start \# \+ 5\) |  
| Sequence 1 | Protein sequence of helix 1 |  
| Sequence 2 | Protein sequence of helix 2 |  
| Helical mask 1 | Mask of helix 1 determining helicity of each amino acid (H \= strictly helical, h \= loosely helical, P \= defines the CA atoms around the PoCA when strictly helical, p \= same, if loosely helical) |  
| Helical mask 2 | Same as above for helix 2 |  
| Fit RMSD 1 | RMSD of a canonical straight helix superimposed on the original helix 1 from the PDB |  
| Fit RMSD 2 | RMSD of a canonical straight helix superimposed on the original helix 2 from the PDB |  
| PoCA shift 1 | Distance of the PoCA calculated on the fit helices from the PoCA calculated from the original helices|  
| PoCA shift 2 |  Same as above for helix 2|

### proteinReport.csv fields

This CSV file contains a list of positions from the protein and extracted information for helanals at each position.  
| Column Name | Content |  
|---|---|   
| PDB Id | PDB identification name |  
| Pos Id | Chain, Residue number and Amino Acid type of the position within the protein Helix |  
| Chain \# | Serial number of the protein chain (starting from 0 for chain A) |  
| Pos \# | Serial number of the residue position (starting from 0\) |  
| Is bonded? | If 1, atoms are bonded within the chain. If 0, atoms are not found within the chain. |  
| Has CA? | If 1, the residue has a CA. If 0, no CA is present (for example, water). |  
| Valid helanal? | If 1, helanal was able to be calculated for this position. If 0, no helanal was calculated. |  
| Hel Height | Helanal calculated height of position from center of the helix |  
| Hel Twist | Helanal calculated twist of position from the center of the helix |  
| Hel Radius | Helanal calculated radius of position from the center of the helix |  
| Helanal strictly helical? | If 1, values correspond to a strict helical geometry. If 0, not strictly helical. |  
| Helanal loosely helical? | If 1, values correspond to a strict helical geometry. If 0, not strictly helical. |  
| Has phi? | If 1, has a phi angle to calculate from CA. If 0, no phi angle to calculate. |  
| Has psi? | If 1, has a psi angle to calculate from CA. If 0, no psi angle to calculate. |  
| Phi | Phi angle of the peptide bond |  
| Psi | Psi angle of the peptide bond |  
| Phi-Psi strictly helical? | If 1, values correspond to a strict helical geometry. If 0, not strictly helical. |  
| Phi-Psi loosely helical? | If 1, values correspond to a loose helical geometry. If 0, not loosely helical. |  
| Has i-4 h-bonding? | If 1, hydrogen bonding was calculated at this position. If 0, no hydrogen bonding was calculated. |  
| H-bond d i-4 | hydrogen bonding distance at position i-4 |  
| Hbonding strictly helical? | If 1, values correspond to a strict helical geometry. If 0, not strictly helical. |  
| Hbonding loosely helical? | If 1, values correspond to a strict helical geometry. If 0, not strictly helical. |  
| Helical segment \# | Serial number of the helical segment (starting from 0\) |

### segmentReport.csv fields

This CSV file contains a list of helical segments extracted from the protein.  
| Column Name | Content |  
|---|---|   
| PDB Id | PDB identification name |  
| Segment \# | Serial number of the helical segment in a chain (starting from 0\) for helix 1 in a pair |  
| Pos Id start | Chain, Residue number and Amino Acid type of the start position of Helix  |  
| Pos Id end | Chain, Residue number and Amino Acid type of the end position of Helix  |  
| Chain \# | Serial number of the protein chain (starting from 0 for chain A) for helix |  
| Pos start \# | Start Residue number for helix 1 in a pair |  
| Pos end \# | End Residue number for helix 1 in a pair |  
| Length | Length of helix |

# Example run

An example of the output of a run is provided in the directory `examples/interhelicalCoordinates_example/`

To rerun the example cd to that directory and use the command to analyze file 6fmx.pdb:  
`$ ../../bin/interhelicalCoordinates 6fmx.pdb --outputdir 6fmx`

The output will be in a new directory "6fmx".  
Directory listing:

`$ ls -l 6fmx/`  
\`total 408  
\-rw-rw-r-- 1 user user  3954 Aug  8 13:31 fit\_000-006.pdb  
\-rw-rw-r-- 1 user user  3559 Aug  8 13:31 fit\_002-005.pdb  
\-rw-rw-r-- 1 user user  3559 Aug  8 13:31 fit\_003-004.pdb  
\-rw-rw-r-- 1 user user  4507 Aug  8 13:31 fit\_004-006.pdb  
\-rw-rw-r-- 1 user user  4428 Aug  8 13:31 fit\_005-006.pdb  
\-rw-rw-r-- 1 user user 14303 Aug  8 13:31 helix\_000.pdb  
\-rw-rw-r-- 1 user user 12802 Aug  8 13:31 helix\_001.pdb  
\-rw-rw-r-- 1 user user 11380 Aug  8 13:31 helix\_002.pdb  
\-rw-rw-r-- 1 user user 10827 Aug  8 13:31 helix\_003.pdb  
\-rw-rw-r-- 1 user user 21097 Aug  8 13:31 helix\_004.pdb  
\-rw-rw-r-- 1 user user 18332 Aug  8 13:31 helix\_005.pdb  
\-rw-rw-r-- 1 user user 20623 Aug  8 13:31 helix\_006.pdb  
\-rw-rw-r-- 1 user user 26706 Aug  8 13:31 pair\_000-006.pdb  
\-rw-rw-r-- 1 user user 22677 Aug  8 13:31 pair\_002-005.pdb  
\-rw-rw-r-- 1 user user 24889 Aug  8 13:31 pair\_003-004.pdb  
\-rw-rw-r-- 1 user user 31841 Aug  8 13:31 pair\_004-006.pdb  
\-rw-rw-r-- 1 user user 29313 Aug  8 13:31 pair\_005-006.pdb  
\-rw-rw-r-- 1 user user  1851 Aug  8 13:31 pairGeometryReport.csv  
\-rw-rw-r-- 1 user user   777 Aug  8 13:31 pairReport.csv  
\-rw-rw-r-- 1 user user 94480 Aug  8 13:31 proteinReport.csv  
\-rw-rw-r-- 1 user user   838 Aug  8 13:31 rerun\_conf.txt  
\-rw-rw-r-- 1 user user   336 Aug  8 13:31 segmentReport.csv

The analysis identified 5 interacting pairs between helices 0-6, 2-5, 3-4, 4-6 and 5-6.  Only in two cases, the PoCA occurs within the physical limits of both helices (pairs 0-6 and 4-6), producing the following interhelical coordinates.

| Helix 1 | Helix 2 | Distance (Å) | Crossing Angle (°) | Z'1 (Å) | ω'1 (°) | Z'2 (Å)| ω'2 (°) |  
|---------|---------|----------|----------------|-----|-----|-----|-----|  
| 0 | 6 | 8.73665 | \-155.255 | 1.34142 | 66.0549 | 0.381219 | 63.6056 |  
| 4 | 6 | 10.4112 | 149.933 | 2.46657 | 17.054 | 2.44107 | 0.949628 |

