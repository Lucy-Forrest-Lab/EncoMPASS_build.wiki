## Definition

The `FixedDict` data structure is a class defined in the `supporting_functions` module. It allows to define dictionaries having a fixed set of keys. **It is not possible to add or remove keys from a Fixed Dictionary. All keys of a `FixedDict` must be of type `str`.**

## Creating a `FixedDict`

The Fixed Dictionary can be created in two ways:
- From a standard dictionary simply through the constructor `FixedDict`: 
```python
fd = FixedDict({"hands" : 2, "arms" : 2})
```
- From a json template file:
```python
fd = FixedDict(json.loads(open("FD_test_1.txt", 'r').read(), object_hook=object_decoder))
```
NB: the `object_decoder` function is also defined in `supporting_functions`

## Saving and converting a `FixedDict` into standard data structures

The Fixed Dictionary cannot be saved as a `pickle` file. (Pay attention: a lot of compressed formats go through `pickle` and will thus suffer the same consequences). In order to save a `FixedDict`, you have to convert it into standard data structures and then save it in the format you wish, like in this example:

```python
pickle.dump(fd.show_dictionary(deeptransparency=True, annotate=True), open("test.pkl", "wb"))
```

## Reading a `FixedDict`

The Fixed Dictionary can be read as a normal dictionary, i.e. through iteration of its keys, by accessing a specific key-value pair, etc.


## Methods

- `show_dictionary`: shows the contents of the `FixedDict` structure. 
`FixedDict` is not _transparent_, i.e. if you type `print(fd)` you will only get the pointer to the object. In order to look inside it, you have to use the method `show_dictionary`. The method will print a formatted printout of the structure's contents and will return the fixed dictionary as a normal dictonary. 
Some useful arguments are:
    - `deeptransparency` [Default: `False`]: forces all nested `FixedDict` and `FixedList` structures to become simple dictionaries and lists
    - `quiet` [Default: `False`]: does not print the formatted version
    - `annotate` [Default: `False`]: the keys corresponding to any nested `FixedDict` and `FixedList` are prepended by `FixedDict::` and `FixedList::`. This option is useful for creating a template json file of your `FixedDict`.
    - `nullify` [Default: `False`]: the values of the returned structure are all set to the empty string `''`. The usual container structures (`tuple`, `list`, `dict`, `set`, `frozenset`, and also `FixedList`) are maintained but emptied. `FixedDict` are maintained, all keys are kept, but their values are set to `''`
- `get_fdict_template`: returns the `FixedDict` empty template. Equal to `show_dictionary(quiet=True, nullify=True)`

