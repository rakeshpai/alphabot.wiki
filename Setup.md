# Setup

This page documents the steps to get this app working on a AlphaBot.

## Prepare

This doc assumes that you have a Raspberry Pi (3, preferably) with a recent copy of Raspbian, its WiFi is already connected to your network, and that you have `ssh` access to it.

Installation takes time, so do the following in preparation:

* Disconnect the Pi from the rest of the bot, and power it using wall power - a USB phone charger will do the job. Don't do the setup while powered using the supplied batteries. Batteries will be drained, it's voltage will drop, the Pi will brownout, and your OS will end up in a weird corrupted state. Guess how I know.

* During the install, it might be a good idea to connect the Pi to an ethernet cable to take advantage of any possible speed improvements. The installation process seems to download the entire Internet, so any speed improvement you can get is worth it.

## Setup
* Update everything. `sudo apt-get update && sudo apt-get upgrade -y`.
* Optional, but recommended: Enable mDNS by installing avahi. mDNS will let you address your AlphaBot with a `alphabot.local` address, instead of using its IP address which can change frequently.
  * `sudo apt-get install avahi-daemon`.
  * Modify `/etc/hostname` to contain just `alphabot`, or use `sudo raspi-config` and modify the hostname. This is the `hostname` part of `hostname.local`, so feel free to add your flair.

  If your dev machine is a Mac, you already have mDNS support on your machine. If you are using Windows or Linux, you might need to install software to use mDNS.

  If you do not want to set up mDNS, you might find it useful to set up a static IP in your router for your bot. The rest of this wiki assumes that you have mDNS configured. If you don't, substitute `alphabot.local` with the bot's IP address.

  (Ok, I didn't want to tell you, but since you insist - the hostname I've used for my bot is `botty`, short for Botty McBotface. I conducted an imaginary Internet poll, and Botty emerged as the most popular name. I decided to stick with it.)

* Install node.js:
  ```
  curl -sL https://deb.nodesource.com/setup_8.x | sudo -E bash - # security warning, of course
  sudo apt-get install nodejs
  ```
* Install this app.
  ```
  wget https://github.com/rakeshpai/alphabot/archive/master.zip
  unzip master.zip
  rm master.zip
  cd alphabot-master
  npm install # This will take a while
  ```

That's it! Everything should be set up correctly.

To run the app, simply type in `sudo npm start`, and follow the instructions on the screen.

## Development

This is optional, and is a matter of preference. During development, I like to have the files available on my local machine, so that I can use my preferred editor on my machine to modify files. I'm using Linux as my dev machine, so I use `sshfs` to mount the app folder from the Pi to my machine.

On my development machine, I type in the following:
```
mkdir alphabot
sshfs pi@alphabot.local:/home/pi/alphabot-master ./alphabot
```

This creates a local folder called `alphabot`, which is used as a mount point for the `alphabot-master` folder on the robot.

The remote folder is unmounted when the Pi is shutdown, or when you type in the following:
```
sudo fusermount -u alphabot
```

You can skip this if you have some other way of working with remote files.