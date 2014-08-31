This page presents some guides to help fix common problems. If your problem is not listed, please file an issue INCLUDING verbose logging. See [README.md](https://github.com/rembo10/headphones/blob/master/README.md) for more information.

## First of all: toggle verbose ##
By default, Headphones does not log verbose (also known as debug information). However, this information is extremely useful in solving problems. There are two ways of toggling verbose mode.

* Modify the command line arguments to include the `--verbose` (or `-v`) option. Do note that the `--verbose` option may conflicts with `--quiet` (web log only) and `--daemon` (no terminal output), but it will always print to the web log.
* Toggle verbose mode via `http://ip:port/toggleVerbose`. You should see in the web log if verbose is turned on or off. This option is not permanent, and will be restored on the next start.

The second option will be the easiest option, especially for Synology users.

## Cannot reach MusicBrainz server ##
_Symptons_:
```
WARNING Attempt to query MusicBrainz for XXXX failed (retried 3 times, caused by: HTTP Error 502: Bad Gateway)
```

_Solutions_:
* In case you're on the VIP server:
  * Make sure you have selected the right mirror under 'Advanced Settings'
  * Check your credentials
* Try a different mirror
* Setup your [own mirror](https://github.com/rembo10/headphones/wiki/Setting-Up-a-Local-Musicbrainz-Mirror)

### Request errors ###
_Symptons_:

You see messages similar to this, while Headphones is searching:
```
ERROR Request raised HTTP error with status code 401 (local request error).
```

_Solutions_:
* Verify your search providers
* See if the status code can help you:
  * 401 &mdash; Unauthorized: check if credentials are required
  * 403 &mdash; Access denied: check if your credentials are correct
  * 404 &mdash; Requested URL not found. Turn on verbose, and see what url is requested
  * 5xx &mdash; Remote server error, nothing you can do right now

## (Auto) update does not work ##
_Symptons_:

Headphones tells you there is a new version available, but you an update fails (the version number does not change).

_Solutions_:

First of all, make sure Headphones has write access to the installation.

The auto-update function of Headphones uses [Git](http://en.wikipedia.org/wiki/Git_(software)) to update to the latest version. It may happen that the auto update will fail, and manual action is required. It is assumed that you have a recent version of Git installed. 

### Manual update ###
Use the following commands to _reset_ your repository.

* `cd /path/to/heapdhones`
* `git branch` should list either `master` or `develop`.
* `git remote show origin` should exist and point to https://github.com/rembo10/headphones
* `git reset --hard` &mdash; this WILL overwrite all local changes! It will spare your config and database.
* `git remote update`
* `git pull origin master` or `git pull origin develop`

### Reinstallation ###
There are some issues with specific version of Headphones for Synology, where the first method will not work (see issues #1770, #1742 and #1774). The following provides some steps to reinstall Headphones, but should be tailored to your specific installation. 

For Synology users it may be necessary to specify the full path to the `git` binary.

* `cd /path/to/heapdhones`
* Backup your database and config file. In my case, I just copy them to the parent folder. Make sure you have copied them!
  * `cp headphones.db* ../`
  * `cp config.ini ../`
* `cd ..`
* `rm -rf /path/to/headphones`
* `git clone https://github.com/rembo10/headphones /path/to/headphones`
* In case you run Headphones as a different user, make sure the Headphones user owns the directory for writing.
  * `chown -R headphones:headphones /path/to/headphones`