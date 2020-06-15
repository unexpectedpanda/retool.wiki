There are two ways you can install and run Retool.

### Binaries

If Git and Python aren't your thing, you can download ZIP files containing
Windows and macOS binaries from the
[dist](https://github.com/unexpectedpanda/retool/tree/master/dist) folder. Make
sure to grab the clonelists + metadata ZIP file as well, and extract them both
into the same folder to install.

### Python

For more code-savvy users, you can clone Retool from this repo and run it with
[Python](https://www.python.org/), which will give you better performance.
Retool requires a minimum of Python 3.8, and needs three additional modules.

To install the modules, assuming you already have Python installed, open
Terminal, Command Prompt, or whatever the CLI is on your system, and type:

```
pip install bs4
pip install lxml
pip install strictyaml
```

### Troubleshooting Python

Some systems have the Python 3.x binary installed separately as `python3`.
You might need to run this instead of `python`.

### Troubleshooting pip

* Some systems have multiple versions of Python installed. You might need to
run `pip3` instead of `pip`.
* Python will complain that the `bs4` module doesn't exist if `pip`
is installing modules to the wrong folder for Python 3.x access. If using
`pip3` instead of `pip` doesn't fix the issue, do a web search to solve the
problem on your OS of choice.