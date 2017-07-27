Welcome to the PlexOnVPS wiki!

### Installing Transmission

* Install Transmission `sudo apt-get install transmission-cli transmission-common transmission-daemon nano`

* Stop Transmission `sudo service transmission-daemon stop`

* Edit Config `sudo nano /var/lib/transmission-daemon/info/settings.json`

Change download and incomplete dir `/home/plex/download

Change rpc-password and rpc-username 

Change rpc-whitelist-enabled to false

* Change download folder to transmission `sudo chown -v -R debian-transmission:debian-transmission /home/plex/download`

* Start transmission `sudo service transmission-daemon start`

* http://server-ip:9091


