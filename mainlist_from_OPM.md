High level EncoMPASS function that returns the list of primary and secondary OPM entries to be considered during this instance of EncoMPASS. Takes into account user selections (see options).

# Input

- `<OrderedDict>` `options`: data structure
- `<OrderedDict>` `locations`: data structure
- [optional] `<dict>` `str_data`: main data structure

# Output

- `<list>` `ids`: list of 2-tuples `(ID, PDBID)` reporting the OPM numerical ID and the PDB code of each primary entry
- `<dict>` `secrep_d`: dictionary ID->[PDBID, ...] associating each primary OPM numerical ID to a list of secondary entries PDB codes

# Options

- `from_repo`: must be used jointly with `offline`
- `offline`: does not connect online for retrieving the entry lists
- `sample_structures`: limits to a given set of entries (still connects online if not told otherwise)

# Note on OPM representative and derivative structures

OPM groups its entries in representation groups. Entries in a same representation group share the same structural qualities (number and extent of TM segments, protein family, etc). For each group, a representative entry is elected (OPM representative structure): its OPM record will report all currently available pieces of information that OPM collects. Entries that have not been chosen for representing a group are the OPM derivative entries, and their record (both on the OPM website and in the json-formatted output of the OPM API) is much less complete. For this reason, EncoMPASS always takes information about entries from the representative entry of the group the entry of interest belongs to.

# Workflow

1. Downloads the current full list of OPM representative entries of type 1 (Transmembrane, that include the 3 classes Alpha-helical polytopic, Bitopic proteins, Beta-barrel transmembrane). The list is a data structure in `json` format. If the `offline` and `from_repo` options are set, it copies the list from the specified path.
Creates and fills `ids`, a list of 3-tuples with the following format: `(<int>ID, <str>PDBID, <bool>is_temporary)`. A temporary entry (for which `is_temporary` will be `True`) is an OPM representative entry that has been included only for allowing one or more of its secondary entries to be described, and it will be removed right after having accomplished its purpose, in the `scan_OPM` function. At this stage, all entries have `is_temporary` set to `False`, but the status can be changed later (see 3.)

2. Downloads the current full list of OPM secondary entries. The list is a data structure in `json` format. This data structure is scanned in order to build `secrep_d`, a dictionary associating each OPM representative entry with all its OPM secondary entries (`<str>PDBID -> [<str>PDBID, ...]`)

3. If the option `sample_structures` is set, it selects the primary and secondary entries corresponding to the `sample_structures` set. When this set contains an OPM secondary entry but not the corresponding OPM representative structure, the latter gets temporarily added to the set, with the `is_temporary` tag set to `True`. This structure will only be present until all the information from OPM hasn't been collected and recorded.

4. *Calls* `write_OPM_representation_chart` for writing the list of OPM representative and derivative entries

5. Prints the statistics associated with this step:
    * current number of OPM representative entries *of type 1* in the OPM database;
    * current *total* number of OPM secondary entries in the OPM database;
    * current number of OPM secondary entries *associated with a representative of type 1* in the OPM database;
    * number of selected OPM representative entries (through the `sample_structures` option);
    * number of selected OPM derivative entries (through the `sample_structures` option);
    * number of "temporary" OPM representative entries, that have been included only for allowing some OPM derivative entries to be correctly described;
    * number of non-recognized entries in the (optional) `sample_structures` list.
