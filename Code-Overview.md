
*Main libraries*
| Name                        | Description                                                |
| ----------------------------|------------------------------------------------------------|
| encompass_tests.py          | Unit tests to be run with pytest |
| initialize_repository.py    | Creates filesystem and support data structures |
| combine_sources.py          | Retrieves data from databases and runs checks | 
| complete_information.py     | Merges information and runs first analyses |
| structure_alignment.py      | Runs structure alignments |
| analysis_parallel.py.       | Creates plots for individual entries |
| create_xml.py	              | Creates squashfs and xml files |
| databasewide_graphs.py      | Creates plots for the entire database |

*Helper files (.txt, etc)*
| Name                        | Description                                                |
| ----------------------------|------------------------------------------------------------|
| define_locations.txt        | Defines dir and filenames for filesystem |
| delete_list.txt             | List of PDB codes that will be disregarded |
| replace_list.txt            | Forces a specific source database for a list of entries |
| deletion_codes.txt          | Lookup table internal codes -> deletion codes |
| deletion_messages.txt       | Messages to be displayed for each deletion code | 
| ignored_passport_codes.txt  | Passport codes that will not be reflected in structure files |
| pdb_atom_dictionary.txt     | List of allowed atom names. Used in: combine_sources.py,complete_information.py |
| pdb_query.json              | Query template for rcsb. Used in combine_sources.py |
| requirements_all.txt        | Requirements list. |
| squashfs_include_list.txt   | List of directories to be included in squashfs |
| str_data_entry_current.json | Template for main data structure |

*Helper libraries (.py)*
| Name                        | Description                                                |
| ----------------------------|------------------------------------------------------------|
| supporting_functions.py     | Main helper library |
| config.py                   | Sets global variables. Used by: supporting_functions.py as a module |
| cbf_colors.py               | Colorblind-friendly colors for all the plots |
| seqid.py                    | Python script used with FrTMAlign in locusts |
| uniprot_requests.py         | Requests Uniprot code lookups. Used by supporting_functions as a module |
| run_locusts_on_analysis.py  | Submits individual plot creation to locusts. Used by: analysis_parallel.py |

*Helper scripts (.sh)*
| Name                        | Description                                                |
| ----------------------------|------------------------------------------------------------|
| batch_download.sh           | For manual updates of the offline mmcif repo |
| create_3dmol.py             | Obsolete: creates 3dmol files for visualization |

*Utils*
| Name                                 | Description                                                |
| -------------------------------------|------------------------------------------------------------|
| check_duplicates_of_duplicates.py    | Checks if redundant chain has another redundant chain as a reference. **Contains paths** |
| extract_from_dstr.py                 | Can extract from main data structure various kinds of complex information |
| find_strange_pdbs.sh                 | Terminal based scripts for finding pdb files with weird properties |
| find_tm_inconsistencies.py           | Finds inconsistencies in the number of TM of equivalent chains |
| fix_datastr.py                       | Finds and fixes problems with primary/secondary classifications of OPM files |
| generate_neighborlists.py            | Generate all neighborlist files (analysis step) |
| move_alignments.py                   | Moves alignments from one location to another. **Contains paths** |
| nostruct_messages.py                 | Checks deleted structures and their messages |
| run_stats.py                         | Prints stats for version table |
| ss_content_per_class.py              | Secondary structure content in alpha/beta structures |
| test_structurewise_table_creation.py | Tests structurewise_table.txt |
| xsd_validation.py                    | Validates xml files against a given xsd file |
| tagorder.py                          | Obsolete: checks on xml |
| create_simple_dictionary.py          | Transforms FixedDict into normal dictionary |
| check_paths_in_xml.py                | Checks that paths in xml files are present in squashfs |


