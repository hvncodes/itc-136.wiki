## Files Used
[stats.sh](https://github.com/hvncodes/itc-136/blob/master/stats.sh)

[stats.desktop](https://github.com/hvncodes/itc-136/blob/master/stats.desktop)

[boat-20181121.png](https://github.com/hvncodes/itc-136/blob/master/boat-20181121.png)

## Desktop Executable
1. cd into your Desktop, create a .desktop file or copy stats.desktop into your Desktop directory (~/Desktop).

This file will need to have the executable permission so use the command: `chmod +x filename` **OR** `chmod 755 filename`, so stats.desktop can show up on the Ubuntu desktop.

2. Download or copy the appropriate image file into the appropriate location for your Desktop Executable, in this case, copy boat-20181121.png into your Desktop directory. This will be the Desktop Executable's icon.

3. Finally, cd into the location of where the executable script should be, in this case, `/usr/local/bin/stats` and copy stats.sh into that directory.

This script will require the executable permission to run and the location will require superuser security privileges, so append `sudo` to your `chmod` command: `sudo chmod +x filename` **OR** `sudo chmod 755 filename`.