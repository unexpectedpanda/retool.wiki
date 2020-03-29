Clonerel is a tool that helps you more easily visualize parent/clone
relationships in dat files, by generating an Excel file. Useful to track down
titles that haven't been assigned parents yet.

## Installation

Clonerel uses openpyxl to generate an Excel file. Install it with `pip`.

```
pip install openpyxl
```

If you haven't already installed them for Retool, you'll need lxml and bs4 as
well.

```
pip install bs4
pip install lxml
```

## Usage

```
python clonerel.py <input dat>
```