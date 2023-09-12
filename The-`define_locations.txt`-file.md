The `define_locations.txt` file is read by the `bind_locations` function in the `initialize_repository` module, and contains the whole file tree of the ENcoMPASS repository that will be created or considered.

Format specifications:
- Empty lines and #-marked comments are not considered
- Just before a locations tree, a tree name (usually in all-capitals) must be specified
- Each subsequent line defines a directory in the file tree and its associated key in the format `key : directory_name`
- `directory_name` can also be a tag (between pointy brackets) which will be replaced by the `bind_locations` function. The only two currently implemented tags are `<src>` (the source path of the EncoMPASS code) and `<main>` (the path to the main folder of the EncoMPASS repository)
- The structure of the tree file is conveyed by the order in which the key-namedir pairs are placed as well as the number of tabs preceeding a pair.

Example:
```
FSYSPATH
src : <src>
main : <main>
        database : database
                selection : selection
                        whole : whole_structs
                        chains : chains
                alns : alignments
                        stralns : stralns
                        strseqalns : str_seqal
```

The tree is called FSYSPATH. At the first level there are two nodes: `src` and `main`. `database` is a child of `main`, and `selection` and `alns` are its children. The path corresponding to `stralns` is: `<main>/database/alignments/stralns/`, where `<main>` will be eventually replaced.

