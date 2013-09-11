Welcome to the BSPWM tutorial. This will hopefully get you all set up and running in bspwm in no time.

**DISCLAMER: BSPWM is in active development** _That means that syntax might have changed since I wrote this tutorial. For the most up to date syntax, please look at the example files in the repository at http://www.github.com/baskerville/bspwm_

If you run into trouble, you can find me in #unixhub at irc.unixhub.net, username earsplit

## Dowload source files and dependencies ##

First you'll want to cd into any folder of your choice and run the following commands:

```
git clone https://github.com/baskerville/bspwm.git
git clone https://github.com/baskerville/sxhkd.git
```

This will clone the repositories needed to install bspwm.

Install any dependencies you may be missing  (there might be more then needed on this list as I didn't explicitly check 

On Debian-based distros:
```
sudo apt-get install xcb libxcb-util0-dev libxcb-ewmh-dev libxcb-randr0-dev libxcb-icccm4-dev libxcb-keysyms1-dev
```


On Arch-based distros:
```
sudo pacman -S libxcb xcb-util xcb-util-keysyms xcb-util-wm
```

## Installation ##

You'll need make and gcc, but you most likely already have these

On Debian-based distros:
```
sudo apt-get install gcc make
```

On Arch-based distros:
```
sudo pacman -S gcc make
```


cd into bspwm, and run the following command:

```
sudo make
sudo make install
```

If the make fails, download any missing dependencies (and email me and tell me your distro / missing packages so i can update this guide for everyone)


Do the same in the sxhkd repository you cloned.

## Configuration ##

Now the fun begins...

Copy `bspwm/examples/bspwmrc` to `~/.config/bspwm/bspwmrc` and run `chmod +x ~/.config/bspwm/bspwmrc`

Copy `bspwm/examples/sxhkdrc` to `~/.config/sxhkd/sxhkdrc`.  Look at this file and learn the key bindings. Change any bindings you don't like.  For instance, I prefer using alt over super (windows key). Change the line at 75 to match your prefered terminal editor (urxvt or xterm HIGHLY recommended over gnome-terminal, termininator)

Open up `~/.xinitrc` and add the following to the bottom:

```
sxhkd &
exec bspwm
```

Make sure your ~/.xinitrc has executable permissions. If not, `chmod +x ~/.xinitrc`

### Additional display manager steps (optional) ###

If you use a display manager (like Lightdm or kdm (this means you Ubuntu folks)) you'll probably want to add an xsession .desktop file.

Make the file /usr/share/xsessions/bspwm.desktop and add the following to it:
```
[Desktop Entry]
Encoding=UTF-8
Name=BSPWM
Comment=Binary Space Partitioning Window Manager
Exec=xinitrc
Type=XSession
```

Link your .xinitrc to an executable file in your path
`ln -s ~/.xinitrc /usr/bin/xintirc`

If you use slim or don't have a login manager, just ignore all of that ^^^^^

## Logging into your new bspwm session ##

Now for the moment of truth. Type startx in your tty.  If all went according to plan, you should be presented with a blank screen.  That's good.  Open up your prefered terminal using whatever key combination / terminal name you chose in your .config/sxhkdrc. If nothing happens, start trouble shooting.

## Troubleshooting ##

The following environmental variables may or may not need to be defined:

```
echo $BSPWM_SOCKET
echo $XDG_CONFIG_HOME
```

If either of these do not respond with a value, then go to your .bashrc or .zshrc and add the following lines:

```
export XDG_CONFIG_HOME="/home/YOURUSERNAME/.config"
export BSPWM_SOCKET="/tmp/bspwm-socket"
```

If this still doesn't work, shoot me an email.


# Adding a panel #

## Installation ##

Install the tools used in the sample panel by cloning the repositories, and running a `sudo make && sudo make install` in each of the cloned repository directories
```
git clone https://github.com/baskerville/sutils.git
git clone https://github.com/baskerville/xtitle.git
git clone https://github.com/LemonBoy/bar.git
```

## Configuration ##

Replace `exec bspwm` in your .xinitrc with the following blob:
```
[ -e "$PANEL_FIFO" ] && rm "$PANEL_FIFO"
mkfifo "$PANEL_FIFO"
exec bspwm -s "$PANEL_FIFO" -p W
```

Add the following to /etc/profile or /etc/zsh/zprofile
```export PANEL_FIFO=/tmp/panel-fifo```

Copy the scripts in `bspwm/examples/panel/panel` and `bspwm/examples/panel/panel_bar` to some directory.  Add this directory to your $PATH using `export PATH=$PATH:/path/to/panel/scripts`.  Make the scripts executable running `chmod +x panel && chmod +x panel_bar`

## Testing and Troubleshooting ##

You can then add the line `panel` to the end of your bspwmrc.  Run a startx again and there should be a panel.  If you don't see it, its most likely because you set up your PANEL_FIFO variable.  do an `echo $PANEL_FIFO`. If nothing is returned, the variable is not getting set.  Log out and log back in, and make sure you put the export command into your /etc/profile or /etc/zsh/zprofile (bash or zsh).

You can also print any errors by adding the following to the end of your exec line in `~/.xinitrc`

`2> ~/.bspwm.log`

This will redirect bspwm's error output to ~/.bspwm.log.  Inspect this file to see if it spits out any errors