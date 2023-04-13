### Dictionaries containing Encompass database information

`encompass_OPM20220812_PDB20220706/logs/cache/str_data_completegen.pkl`  

The keys for how to read this database are stored in a json file, e.g.:
`../tests/encompass_OPM20220812_PDB20220706/logs/cache/str_data_template.json`  

structurewise_table.txt  
.scheduled_alignments.dat  


### How to query the dictionaries
Example of finding problematic cases:  
`python3 list_of_problematic_opm.py`  
uses the supporting_functions to read the pkl with the help of the json file.

