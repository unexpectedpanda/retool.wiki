### For those familiar with Git and Python
Clone Retool from this repo and run it with
[Python](https://www.python.org/). Retool requires a minimum of Python 3.8,
and needs additional modules to be installed.

To install the modules, assuming you already have Python installed, open
Terminal, Command Prompt, or whatever the CLI is on your system, and type:

```shell
pip install bs4 lxml strictyaml pysimpleguiqt
```

#### I'm seeing a libxcb error in Linux when using retool-gui.py

Looks like some installs are a bit wonky when it comes to libxcb. This worked
for me on a fresh install of Ubuntu 20.04:

```
sudo apt-get install libxcb-randr0-dev libxcb-xtest0-dev libxcb-xinerama0-dev libxcb-shape0-dev libxcb-xkb-dev
```

#### Troubleshooting Python

Some systems have the Python 3.x binary installed separately as `python3`.
You might need to run this instead of `python`.

#### Troubleshooting pip

* Some systems have multiple versions of Python installed. You might need to
run `pip3` instead of `pip`.
* Python will complain that the `bs4` module doesn't exist if `pip`
is installing modules to the wrong folder for Python 3.x access. If using
`pip3` instead of `pip` doesn't fix the issue, do a web search to solve the
problem on your OS of choice.

### For Windows users only familiar with graphical interfaces
Fear not! You can get going in a few steps:

1. Make sure you're connected to the internet for the entire procedure.
1. Download [Python](https://www.python.org/downloads/) and run the installer.
1. On the first screen, select **Add Python [version] to PATH**, then click
   **INSTALL NOW**.
1. After the installation completes,
   [download the most recent release of Retool as a ZIP file](https://github.com/unexpectedpanda/retool/archive/master.zip),
   then extract it to a folder of your choice.
1. In that folder, double click `install-dependencies.bat`.
1. When the command line window disappears, double click `retool-gui.py` to
   run Retool.

From this point onwards, you'll only need to double click `retool-gui.py` to run
the program.

When opportunity presents, take time to learn the command line &mdash; it can do
some pretty cool things!