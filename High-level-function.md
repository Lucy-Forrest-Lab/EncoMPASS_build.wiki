A high-level EncoMPASS function is a function that strongly depends on the EncoMPASS workflow and data structures.
Functions taking EncoMPASS data structures such as `options`, `locations` or `str_data` are high-level functions.

# General format
A high-leve function always has the following format:
1. Short description. In case the function takes in `str_data` and modifies it, the description must state so
2. Definition of global EncoMPASS variables
3. In case it takes `options` or `locations`, definition of one alias for each option or location used
4. (optional) Definition of a dictionary for collecting statistics
