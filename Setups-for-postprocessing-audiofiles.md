###Short Beets-setup-guide for ubuntu:
  
`sudo apt-get install python-dev python-setuptools python-pip`  
`git clone https://github.com/sampsyo/beets.git .beets`  
`cd .beets`  
`python setup.py install`  

Create the file .beetsconfig (nano ~/.beetsconfig) in your homedirectory and write at least the next lines in it:  
`[beets]`  
`directory: /path/to/where/you/keep/your/music`  
`library: /.beets/data/musiclibrary.blb`   

Setup is done. Now you need a postprocessingscript. I suck @ python, so I've done it in bash.  

Create Headphones2Beets.sh in your postprocessingdirectory and add the following lines to it:  
`#!/usr/bin/env bash`   
`#`  
`beet import $1`  

After that 'sudo chmod +x Headphones2Beets.sh' and you are good to go. 
Just make sure you set it as script on the category in Sabnzbd that Headph ones sends nzb's to.

###Another solution for postprocessing Headphones (Ubuntu/Debian):
Another solution is AlbumIdentify, that also adds replaygain to all your files (optional).
You can install Albumidentify (and Headphones) with this script: http://dl.dropbox.com/u/18712538/LaSi/LaSi.sh  

`wget http://dl.dropbox.com/u/18712538/LaSi/LaSi.sh`  
`sudo chmod +x LaSi.sh`  
`./LaSi.sh`  



