## Definition

The `FixedList` data structure is a class defined in the `supporting_functions` module. It allows to define lists that can only be composed of instances of the same `FixedDict` template.

## Creating a `FixedList`

The Fixed List can be created from a standard dictionary simply through the constructor `FixedList` and give it the `FixedDict` that will be the template of each of its elements: 
```python
fl = FixedList(FixedDict({"hands" : 2, "arms" : 2}))
```

## Saving a `FixedList` 

The Fixed List cannot be saved as a `pickle` file. (Pay attention: a lot of compressed formats go through `pickle` and will thus suffer the same consequences). In order to save a `FixedList`, you have to convert it into standard data structures and then save it in the format you wish, like in this example:

```python
pickle.dump(fl.show_list(deeptransparency=True, annotate=True), open("test.pkl", "wb"))
```


## Methods

- `show_list`: shows the contents of the `FixedList` structure. 
`FixedList` is not _transparent_, i.e. if you type `print(fl)` you will only get the pointer to the object. In order to look inside it, you have to use the method `show_list`. The method will print a formatted printout of the structure's contents and will return the fixed list as a normal list. 
Some useful arguments are:
    - `deeptransparency` [Default: `False`]: forces all nested `FixedDict` and `FixedList` structures to become simple dictionaries and lists
    - `quiet` [Default: `False`]: does not print the formatted version
    - `annotate` [Default: `False`]: the keys corresponding to any nested `FixedDict` and `FixedList` are prepended by `FixedDict::` and `FixedList::`. This option is useful for creating a template json file of your `FixedDict`.
    - `nullify` [Default: `False`]: the values of the returned structure are all set to the empty string `''`. The usual container structures (`tuple`, `list`, `dict`, `set`, `frozenset`, and also `FixedList`) are maintained but emptied. `FixedDict` are maintained, all keys are kept, but their values are set to `''`
- `get_fdict_template`: returns the `FixedDict` empty template for the elements of the `FixedList`

