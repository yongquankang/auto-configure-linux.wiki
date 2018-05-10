Welcome to the auto-configure-linux wiki! This script is implemented in Python encapsulated with Expect as well, which aims to configure Linux kernel automatically.
# Entry of the script do_config(item, val)
which calls write_config(item, val) first, if write_config configures the item properly, the script returns, or it goes to parse the dependencies and to configure dependencies first.
## write_config(item, val)
validate_config(item, val) to check if the item is configured already, if not, write the configure item to defconfig file and call make_config to run "make config" by expect script. make_config may fail if dependency parsing is needed.
### make_config(item, val)
make_config invoke "make config" by expect, which will find the matched item to configure value to the specific item just like human interaction.
## menuconfig_item
menuconfig_item invoke "make menuconfig" by expect to parse the string of dependency, slected, type, value etc. After get the dependency string, boolOfString(deps) will return True of False to judge if the dependency is passed or not.
### If the dependency is failed, the script tries to call do_config for sub-items of the dependency-string to fix the dependency, it goes to the entry again recursively.

