The `locations` data structure is entirely defined by the file `define_locations.txt`. It is created by the function `read_locations_file` in the `initialize_repository` module.
`locations` is a nested dictionary containing three main parts :
- `locations['FSYSPATH']` contains a dictionary of all the file system subdirectories. The dictionary is used by the function `bind_locations` for building the file system, and it is its only reference. All the paths mentioned in this dictionary are absolute paths. The `locations['FSYS']` dictionary is a copy of the `locations['FSYSPATH']` where all the paths are made relative to the root directory of the database.
- `locations['SYSFILES']` contains a dictionary of all the system files that EncoMPASS uses for performing tasks.
- `locations['EXTERNAL']` contains the URL that must be queried by EncoMPASS in order to retrieve data. **OBSOLETE? MOVE TO OPTIONS?**

