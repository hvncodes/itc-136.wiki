# Thought Dump from 11/21/2018

## cd Desktop

## vim stats.desktop


### [Desktop Entry]

### Version=5.0

### Name=NameGoesHere

### Comment=CommentGoesHere

### Exec=/usr/bin/gnome-terminal -e "bash -c '/usr/local/bin/stats; bash'"

### Icon=/home/USER/Desktop/NAME_OF_ICON.png

### Terminal=false

### Type=Application

### Categories=Utility;Applications;


## ls -la

## chmod 755 stats.desktop OR chmod +x stats.desktop

## ls -la


sudo cp stats.sh /usr/local/bin/stats

cd into our local github dir and copy stats.sh into /usr/local/bin/stats


## sudo chmod +x /usr/local/bin/stats to get past past permission denial

## add the execute permission for /usr/local/bin/stats, this will show the desktop icon with the image



ls (currently in ~/Desktop)

cp stats.desktop ~/itc-136

cd ~/itc-136

ls

git status

git add .

git commit -m "upload stats.desktop to github"

git push

git status


## cd ~

## pwd (/home/jnguyen01 ...basically this is what ~ stands for)

## cd /home/jnguyen01/Desktop (same as ~/Desktop)