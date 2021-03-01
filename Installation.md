How you download and install Retool will depend on your level of comfort with
code.

### For Windows users only familiar with graphical interfaces
You can get going in a few easy steps:

1. Download the [latest binary](https://github.com/unexpectedpanda/unexpectedpanda.github.io/raw/main/files/retool-latest-win-x86-64.zip)
   for Windows.
2. Extract the ZIP file to a folder of your choosing.
3. Double click `retool-gui.exe`. It will show a command prompt window, and then
   a few seconds later the GUI will load. The startup is a little slow as the
   bundle has to load the Python interpreter first.
4. Click **File > Check for clone list updates** to download the latest clone
   lists and metadata.

Don't close the command prompt window as it'll close the GUI as well. It also
serves a useful purpose &mdash; it shows you the output of the program when
you're processing a dat file.

### For those familiar with Git and Python
Clone Retool from this repo and run it with
[Python](https://www.python.org/). Retool requires a minimum of Python 3.8,
and needs additional modules to be installed.

To install the modules, assuming you already have Python installed, open
Terminal, Command Prompt, or whatever the CLI is on your system, and type:

```shell
pip install bs4 lxml strictyaml pysimpleguiqt
```

On systems that have both Python 2 and 3 installed, you might need to run `pip3`
instead of `pip`.

### Linux

If you get a libxcb error in Linux when launching `retool-gui.py`, this fixed
he problem for me in Ubuntu 20.04:

```
sudo apt-get install libxcb-randr0-dev libxcb-xtest0-dev libxcb-xinerama0-dev libxcb-shape0-dev libxcb-xkb-dev
```