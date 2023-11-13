1. Lists cache file and mounts the select range of numbers or individual numbers, if the list cache does not correspond to the disk drive or path, refresh ISO cache from menu.

2. Unmounts ISOS based on a list  of `/mnt`.

3. The same as 2. but faster does not use a list and is more aggressively multi-threaded, if you just want to unmount everything fast, use this instead of 2.

4. Conversion tools menu, divided between `bin2iso` and `mdf2iso`.

5. Lists the mountpoins under `/mnt` without the iso extensions

6. Updates cache, cache file is 50mb max file located at `~/.cache/iso_cache.txt`, if you run the app as ROOT it will be in the corresponding ROOT directory.

7. Exits the app.