These steps are presented as guidelines. Your results may vary, depending on operating system, installation path and other settings.

For any installation, consider turning off the setting `Launch Browser on Startup`, so it doesn't launch when starting your computer.

## Ubuntu
This installation assumes Headphones is installed to `/opt/headphones`. Make sure all paths are correct and accessible. A common mistake is that a daemon user has no write permissions.

* `cd /opt/headphones`
* `sudo touch /etc/default/headphones`
* Optional:
  * `sudo adduser --system --no-create-home headphones`
  * `sudo chown headphones:nogroup -R /opt/headphones`
* Adjust settings in `/etc/default/headphones`. See the comments in `/opt/headphones/init-scripts/init.ubuntu` for the list of parameters.
* `sudo chmod +x /opt/headphones/init-scripts/init.ubuntu`
* `sudo ln -s /opt/headphones/init-scripts/init.ubuntu /etc/init.d/headphones`
* `sudo update-rc.d headphones defaults`
* `sudo service headphones [start | stop | reload | restart]`

## Synology  

* Go to your DSM > Users > Create user and create user `headphones`
* `chown -R headphones:users /volume1/@appstore/headphones`
* `wget -O /opt/etc/init.d/S99headphones.sh http://dl.dropbox.com/u/5653370/syn_files/headphones/S99headphones.sh`
* `chmod a+x /opt/etc/init.d/S99headphones.sh`
* `/opt/etc/init.d/S99headphones.sh [start | stop | restart | update]`

## Mac OS X
Tested on Mac OS X 10.8.2. Create the file `~/Library/LaunchAgents/com.rembo10.headphones.plist`, and add the contents below. Be sure to update the path to `Headphones.py`

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
      <key>Label</key>
      <string>com.rembo10.headphones</string>
      <key>ProgramArguments</key>
      <array>
             <string>/usr/bin/python</string>
             <string>/path/to/headphones/Headphones.py</string>
      </array>
      <key>KeepAlive</key>
      <true/>
</dict>
</plist>
```

To start/stop the service manually, run: `launchctl [load | unload] ~/Library/LaunchAgents/com.rembo10.headphones.plist`