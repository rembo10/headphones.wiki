This guide assume you have Python 2.6 or 2.7 installed already. Note that Python 3.x is not supported.

## Synology NAS
1. Add the [SynoCommunity package repository](https://synocommunity.com/)
2. Download and install HeadPhones from the package center
3. Headphones can be accessed at `http://ipadress_synology:8181`

## Windows
[Screenshot Guide including Git, Python and Startup Script](http://www.htpcguides.com/install-headphones-windows-usenet-torrent-music/)

1. Download Headphones from GitHub: https://github.com/rembo10/headphones/zipball/master
2. Extract the ZIP file.
3. Double click `Headphones.py`.
4. Headphones will be loaded in your browser or listening @ http://localhost:8181.
5. Create a shortcut to `Headphones.py` and copy that to your startup folder (`C:\Documents and Settings\<Username>\Start Menu\Programs\Startup`) to startup Headphones when Windows starts. 

## Mac OSX
[Screenshot Guide](http://www.htpcguides.com/install-headphones-mac-osx-usenet-torrent-music/)

1. Download Headphones from github: https://github.com/rembo10/headphones/zipball/master
2. Extract the zip to `/Applications/Headphones`.
3. Open a terminal (in /Applications/Utilities)
4. Type: cd and drag the extracted Headphones-folder into the terminal.
5. Type: python Headphones.py
6. Headphones will be loaded in your browser or listening @ http://localhost:8181.  
6. To start Headphones on startup, refer to [[Install as a daemon]]

## Linux (terminal installation)
1. Install git (e.g. apt-get install git-core)
2. Type: git clone https://github.com/rembo10/headphones.git
3. Type: cd headphones
4. Type: python Headphones.py
5. Headphones will be loaded in your browser or listening @ http://localhost:8181
6. To start Headphones on startup, refer to [[Install as a daemon]]

## Raspberry Pi
[Full Guide including Startup Script](http://www.htpcguides.com/install-headphones-raspberry-pi-usenet-music/)