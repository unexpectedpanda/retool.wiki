The preferred method of using Retool is through Python. If you don't know
Python or don't want to deal with code, download the appropriate ZIP file in
the [dist](https://github.com/unexpectedpanda/retool/tree/master/dist) folder
for Windows or MacOS. Extract and run the executable files directly, no
installation is required. Only 64-bit executables are supported.

Otherwise, Retool requires a minimum of
[Python 3.5](https://www.python.org/), and needs two additional modules. First,
clone this repo to get the latest version of Retool. Then, to install the
modules, assuming you already have Python installed, open Terminal, Command
Prompt, or whatever the CLI is on your system, and type:

```
pip install bs4
pip install lxml
```

## Troubleshooting Python
Some systems have the Python 3.x binary installed separately as `python3`.
You might need to run this instead of `python`.

## Troubleshooting pip
* Some systems have multiple versions of Python installed. You might need to
run `pip3` instead of `pip`.
* Python will complain that the `bs4` module doesn't exist if `pip`
is installing modules to the wrong folder for Python 3.x access. If using
`pip3` instead of `pip` doesn't fix the issue, do a web search to solve the
problem on your OS of choice.