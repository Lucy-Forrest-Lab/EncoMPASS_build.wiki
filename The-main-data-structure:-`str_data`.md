`str_data` collects all the sequence, structure, and symmetry information about each EncoMPASS entry, including the process that each of them underwent during the EncoMPASS run. `str_data` is a dictionary whose keys are the PDB entries considered by EncoMPASS. Each key is associated to a FixedDictionary that collects all the information about the entry.

For creating a new, empty instance of `str_data`, use the function `define_str_data_entry` from the module `supporting_functions`. This function reads the `str_data_entry_current.json` template file and creates the FixedDictionary that corresponds to that template. 
`str_data` can be written into and read from a .pkl file:
- for **reading `str_data` from a pickle file**, use the function `read_checkpoint` from the module `supporting_functions`:
```python
from supporting_functions import read_checkpoint
str_data = read_checkpoint('str_data.pkl', '/path/to/template/str_data_entry_current.json')
```
- for **writing `str_data` into a pickle file**, use the function `write_checkpoint` from the module `supporting_functions`: 
```python
from supporting_functions import write_checkpoint
write_checkpoint(str_data, 'str_data.pkl')
```

Because of its importance and for debugging reasons, different snapshots of `str_data` are saved during the EncoMPASS run. They are kept in the `logs/cache/` directory. The main snapshots are:
- str_data_completegen.pkl : `str_data` right after EncoMPASS has written the final version of its EncoMPASS coordinate files
- str_data_straln.pkl : `str_data` after the sequence and structure alignment process. Also contains information about each structure's sequence and structural neighbors