Parses whatever file written in mmCIF format, independently of the source and the keywords used.
Returns:
1) A list of tables (i.e. lists of lists) each one containing a section of the mmCIF file. Each table's first row contains the column names. Remark: it does not matter whether the mmCIF section is a `_loop` or not: the format of this data structure is always the same. In case the section is not a `_loop`, the table will only have two rows: the one of the column names and the one of the (unique) values for each keyword.
2) A dictionary containing all keywords appearing as column names. Each keyword is associated with a 2-tuple of `int`: `(table_id, column_id)`.

### Example: how to retrieve values corresponding to a keyword

Store the two outputs:

`all_loops, loop_keys = parse_mmCIF_format(mmcif_filename)`

Suppose you want to print all values of the keyword `_entity.id`:

```
table_id, column_id = loop_keys['_entity.id']
for row_id in range(1,len(all_loops[table_id])):
    print(all_loops[table_id][row_id][column_id])
```