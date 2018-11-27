# File
[whereami.sh](https://github.com/hvncodes/itc-136/blob/master/whereami.sh)

# How to Use
1. Open your command line terminal
2. Download or copy whereami.sh into your working directory
3. Run `bash whereami.sh`

# How it Works
To find the users current location, the script runs `pwd` (Path Working Directory) command.

To find out the user's username, the script runs the `whoami` command, which simply writes the username of the owner of the current login session

To find out the user's User ID, the script runs the id command with the `-u` option followed by the username in question.

To figure out what Superuser privileges the user may or may not have, the script runs the `sudo` (superuser do) command with the `-l` to list the sudo privileges of all users. If the user as sudo privileges they will see:

> User _username _ may run the following commands on this host:
> 
> (ALL : ALL) ALL

To find out which processes the user is running, the script runs the `ps` (Process Status) command with the `-u` option followed by the username.