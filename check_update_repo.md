High level function in the `combine_sources` library that determines whether the present EncoMPASS repository must be updated. This is the function that commands update in a regular-update use of an EncoMPASS repository. In case a new EncoMPASS repository is instanced, the "update" instruction is interpreted as a "create" instruction.

# Input
- `<OrderedDict>` `options` data structure
- `<str>` `lastddate_filename`: path to the log file where update dates are written. ASSUMPTION: the file is in the main directory of the current EncoMPASS repository
- [optional] `<bool>` `record` [default: `False`]: in case an update is issued, a new time stamp with the current time is written into `lastddate_filename` 

# Output
- `<bool>` `update_repo`

# Workflow

The function uses a service file (`lastddate_filename`) that must be contained in the main folder of the current EncoMPASS repository. This file contains a list of time stamps: the epoch time in seconds (1st column) and the human-readable time-date stamp (following columns).
The function returns `True` in one of these cases:
- The option `force_update` is present;
- There is no `lastddate_filename` file (i.e. the repository is empty - it's not an update, but a creation);
- The file `lastddate_filename` is there, but the time passed from the latest update time stamp is longer (in days) than the `download_date_threshold` value. 

If the `record` optional parameter is equal to `True`, a new time stamp will be added to the `lastddate_filename` file.