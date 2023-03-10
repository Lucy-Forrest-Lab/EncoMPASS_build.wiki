Low level, specific function that writes a list of OPM representative and derivative entries, in a human-readable format

# Input

`<list>` `ids`: list of 3-tuples `(<int>ID, <str>PDBID, <bool>is_temporary)` describing an OPM entry. `ID` is the OPM ID. `is_temporary` tells whether the entry will be really considered in EncoMPASS or if it is there only to bridge information to some of its derivative entries. (Only OPM representative entries can be temporary)
`<dict>` `secrep_d`: dictionary associating each OPM representative entry PDB code to the list of all its OPM derivative entry PDB codes
`<str>` `OPMreprchart`: path to the output file

# Output

None

# Workflow

1. Starting from the information in `ids` and `secrep_d`, writes in a `tsv` file an ordered list of OPM entries, the `representatives.txt` file.