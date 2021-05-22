# Installing Piano Video

## Download the Piano Video package (written in Python)

* Download the [latest release][latest] (recommended)
* Or, download the [latest commit][main] (more features, but may be unstable)

## Running the Python Programs

### Installing the Debian Package (Unix/Linux Systems)

1. Download the file from the latest release (ends in `.deb`)
2. Run `sudo dpkg -i pvid_0.0.1.deb`. Version numbers and file names vary.
3. Test by typing `pvid` in the terminal.

### Running the Latest Commit

1. Extract the `.zip` file downloaded.
2. Find `main.py`. It will be in the main folder for releases, and inside `src` for the latest commit.
3. Make sure you have installed [these][pkgs] Python packages
4. Run the command `python main.py`. You should see text similar to this:
```
usage: main.py [-h] -s SETTINGS -o OUTPUT [-m MODE] [-f FRAME]
main.py: error: the following arguments are required: -s/--settings, -o/--output
```
Ignore the error for now. If you see text similar to this, it is working properly.

[latest]: https://github.com/HuangPatrick16777216/piano_video/releases/latest
[main]: https://github.com/HuangPatrick16777216/piano_video
[pkgs]: https://github.com/HuangPatrick16777216/piano_video/blob/main/requirements.txt