# Info taken from 2017 labguru protocol

### File system and repositories

The file system is generated at the beginning of the procedure and its addresses are stored in the locations dictionary. This way, the developer won't write any path in the code, but will refer to a location by calling the corresponding key of the locations dictionary. For example, in order to access the path to the main folder, the user will write locations['FSYS']['main'] for the relative path and locations['FSYSPATH']['main'] for the absolute one.
The main directory contains the following folders:
- OPM/, PDB/, PDBTM/ contain respectively the pdb, fasta and html files downloaded from the three databases
- ENC/ contains the structures considered in EncoMPASS, which have undergone a homogenization process. 
- database/ contains the structures in their final form, i.e. inserted in the model lipid bilayer. It also contains all sequence and structure alignments produced by FrTMAlign
- logs/ contains the log files of the HPC processes - PPM and/or FrTMAlign