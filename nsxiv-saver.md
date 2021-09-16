this script allows the use of nsxiv as a screensaver module with xsecurelock 

save it as saver_nsxiv
```sh
#!/bin/sh
delay=1
images=~/Pictures
geometry=$(xdpyinfo | grep 'dimensions:' | cut -d' ' -f7)
nsxiv -bf -r -S "$delay" -e "$XSCREENSAVER_WINDOW" -g "$geometry" -s F "$images"
#         ^ remove if you don't want images from the sub-directories
```
then all you have to do to use it as your screensaver module is to add this:
```sh
XSECURELOCK_SAVER=/full/path/to/saver_nsxiv 
```
to the either the script used to run xsecurelock or export it as an ENV variable in `~/.bash_profile` or `~/.zprofile` 