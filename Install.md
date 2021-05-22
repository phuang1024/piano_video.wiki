# Installing Piano Video

## Download the Piano Video package (written in Python)

* Download the [latest release][latest] (recommended)
* Or, download the [latest commit][main] (more features, but may be unstable)

## Running the Python Programs

1. Extract the `.zip` file downloaded.
2. Find `main.py`. It will be in the main folder for releases, and inside `src` for the latest commit.
3. Make sure you have installed [these][pkgs] Python packages
4. Run the command `python main.py`. You should see this text:
```
usage: main.py [-h] -s SETTINGS -o OUTPUT [-m MODE] [-f FRAME]
main.py: error: the following arguments are required: -s/--settings, -o/--output
```
Ignore the error for now. If you see text similar to this, it is working properly.

[latest]: https://github.com/HuangPatrick16777216/piano_video/releases/latest
[main]: https://github.com/HuangPatrick16777216/piano_video
[pkgs]: https://github.com/HuangPatrick16777216/piano_video/blob/main/requirements.txt