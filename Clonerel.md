Clonerel generates an Excel file from any parent/clone dat file, like those that
have been created by Retool using the `-x` option. It helps you to more easily
visualize parent/clone relationships in the dat, and track down titles that
haven't been assigned parents yet.

## Installation

Clonerel uses openpyxl to generate an Excel file. You'll need at least OpenPyxl
v3.03 to avoid a fun crash bug. Install it with `pip`.

```shell
pip install openpyxl
```

If you haven't already installed them for Retool, you'll need also lxml and
bs4.

```shell
pip install bs4
pip install lxml
```

## Usage

```shell
python clonerel.py <input dat>
```