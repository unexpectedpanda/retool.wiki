Clone lists are JSON files that manually define relationships between titles
that Retool doesn't automatically pick up. They're useful both for matching
titles of completely different names, and for overriding some of the default
choices that Retool makes.

Clone lists are stored in the `clonelists` subfolder, organized by system name.
Retool selects the correct clone list by checking the `<name>` tag in the
header of an input dat, then looking for a matching filename in the
`clonelists` folder. If the matching file isn't found, then only Retool's
automatic parent/clone detection is used.


## Updating clone lists

You can update them from the GUI using the **File** menu, by running
`updateclonelists.py`, or by downloading them yourself from this repository.


## Editing and creating clone lists

If you're going to edit or create clone lists, you'll need to understand
JSON, arrays, objects, full names,
[short names](/unexpectedpanda/retool/wiki/Terminology#short-names), and how
Retool interprets the clone lists.

Each clone list JSON file can contain up to five different top-level keys,
depending on the specific needs of the input dat file. Not every JSON
file has or needs every key. The keys are as follows:

* [description](#description)
* [compilations](#compilations)
* [overrides](#overrides)
* [conditional overrides](#conditional-overrides)
* [renames](#renames)

### Description

The description key holds information related to the clone list itself:
namely the system name and the last time the file was updated. This
information is not used by Retool, its main purpose is to make
maintenance easier.

### Compilations

The [compilations](/unexpectedpanda/retool/wiki/Usage-and-options#compilations)
key lists all titles that will be removed when the user specifies the `-u`
option.

Titles are listed as full names inside a single array.

#### Example

```json
"compilations": [
    "King of Fighters 2000-2001, The (Europe)"
]
```

### Overrides

Overrides change how Retool treats a title, by assigning it a different
short name. This is particularly useful to work around problems where
games have the same name, but are entirely different in content.

For example, Japan's _King's Field_ was never released in the USA.
_King's Field_ in the USA is known as _King's Field II_ in Japan.

To get around this, we can assign _King's Field (Japan)_ a unique short name,
to stop it being grouped automatically with _King's Field (USA)_.

```json
"overrides": {
    "King's Field (Japan)" : ["King's Field (Japan)", false]
}
```

The format is as follows:

`"full or tag free title to override": ["new short name": boolean]`

When the boolean is set to `False`, the key is matched against the
title's tag free name. When set to `True`, it's matched against the full name.

You can also force Retool to match a title with another title in the dat file
by setting the new short name to the same as other title's short name:

```json
"overrides": {
    "Silent Hill 2 (USA) (En,Ja,Fr,De,Es,It) (v2.01)": ["Silent Hill 2 - Director's Cut", true]
}
```

### Conditional overrides

Conditional overrides only happen when a specific region is ordered higher than
another in `user-config.yaml`.

Set the key to the full name of the title, then inside a dictionary add the new
short name under `new_group`, and what `region` needs to be `higher_than` another
region for the override to take place.

In the following example, When Japan is set higher than Europe,
_Dragon Blaze (Europe)_ and _Sol Divide (Europe)_ become clones of
_Psikyo Shooting Collection Vol. 3 - Sol Divide & Dragon Blaze (Japan)_. However, if
Europe is higher than Japan, then
_Psikyo Shooting Collection Vol. 3 - Sol Divide & Dragon Blaze (Japan)_ becomes a
clone of _Dragon Blaze (Europe)_, and _Sol Divide (Europe)_ is left alone.

It is rare to use a conditional override, and often it's used to make sure there
aren't any clashes when exporting in a
[legacy parent/clone format](/unexpectedpanda/retool/wiki/Usage-and-options#export-in-legacy-parentclone-dat-form).


```json
"conditional_overrides": {
    "Dragon Blaze (Europe)": {
        "new_group": "Psikyo Shooting Collection Vol. 3 - Sol Divide & Dragon Blaze",
        "condition": {
            "region": ["Japan"],
            "higher_than": ["Europe"]
        }
    },
    "Sol Divide (Europe)": {
        "new_group": "Psikyo Shooting Collection Vol. 3 - Sol Divide & Dragon Blaze",
        "condition": {
            "region": ["Japan"],
            "higher_than": ["Europe"]
        }
    },
    "Psikyo Shooting Collection Vol. 3 - Sol Divide & Dragon Blaze (Japan)": {
        "new_group": "Dragon Blaze",
        "condition": {
            "region": ["Europe"],
            "higher_than": ["Japan"]
        }
    }
}
```

### Renames

The renames key is the workhorse of the clone lists &mdash; this is where all
the different regional names and variations for titles are stored.

Renames exclusively use short names, and are specified in the following format:

```json
"renames": {
    "007 - From Russia with Love": [
        ["007 - Russia yori Ai o Komete", 1]
    ]
}
```

As a rule of thumb, set the key to the USA, European, or Japanese title, in
that order. Where those regions don't exist, use the region order as specified
in the `default_region_order` key in `internal-config.json` to guide you.

#### Priorities

The `1` at the end of the array containing _007 - Russia yori Ai o Komete_
is that title's priority. A priority is a number from 1&ndash;10, where 1 is
the highest. The key for a title is always set to priority 1. For the most
part, you'll usually be setting the priority to 1 &mdash; this means it is
equal priority with the title in the key, and what title gets selected as the
1G1R title will depend on region order and other user settings.

You'll only need to use priorities 2&ndash;10 if a single region contains
multiple versions of a title with different names. In this case, priority
ordering comes into play.

In the following example, Germany has two versions of
_Alone in the Dark - The New Nightmare (Disc 1)_. The first is automatically
picked up by Retool, as it has the same name as the USA version and others
in the dat file. The second version, however, comes from a German coverdisc,
_PC Games DVD 08-2005 (Disc 1) (Daten-Bereich)_. To make sure we get the retail
German version and not the coverdisc if the user selects Germany as a high
region priority , the coverdisc is set to priority 2.

```json
"Alone in the Dark - The New Nightmare (Disc 1)": [
    ["Alone in the Dark - The New Nightmare", 0],
    ["PC Games DVD 08-2005 (Disc 1) (Daten-Bereich)", 2]
]
```

#### Special priorities: supersets

There are two special priorities. A priority of `-1` is reserved exclusively
for supersets. If a superset title has less discs than its original, it needs
to be listed against all the original discs. For example:

```json
"Blitzkrieg - Burning Horizon (Disc 1)": [
    ["Blitzkrieg Anthology", -1]
],
"Blitzkrieg - Burning Horizon (Disc 2)": [
    ["Blitzkrieg Anthology", -1]
],
"Blitzkrieg - Rolling Thunder (Disc 1)": [
    ["Blitzkrieg Anthology", -1]
],
"Blitzkrieg - Rolling Thunder (Disc 2)": [
    ["Blitzkrieg Anthology", -1]
]
```

If there are clones of superset titles across regions, they _must_ be listed
in the same order as their standard rename entries. Note the last entry in the
following example has the Sega CD version as the key, and the Mega CD version
inside the value. That order must be observed wherever these titles are listed
with a region priority of `-1`.

```json
"Slam City with Scottie Pippen (Disc 1) (Fingers)": [
    ["Slam City with Scottie Pippen (Disc 1) (Fingers) (Sega CD 32X)", -1],
    ["Slam City with Scottie Pippen (Disc 1) (Fingers) (Mega-CD 32X)", -1]
],
"Slam City with Scottie Pippen (Disc 2) (Juice)": [
    ["Slam City with Scottie Pippen (Disc 2) (Juice) (Sega CD 32X)", -1],
    ["Slam City with Scottie Pippen (Disc 2) (Juice) (Mega-CD 32X)", -1]
],
"Slam City with Scottie Pippen (Disc 3) (Mad Dog)": [
    ["Slam City with Scottie Pippen (Disc 3) (Mad Dog) (Sega CD 32X)", -1],
    ["Slam City with Scottie Pippen (Disc 3) (Mad Dog) (Mega-CD 32X)", -1]
],
"Slam City with Scottie Pippen (Disc 4) (Smash)": [
    ["Slam City with Scottie Pippen (Disc 4) (Smash) (Sega CD 32X)", -1],
    ["Slam City with Scottie Pippen (Disc 4) (Smash) (Mega-CD 32X)", -1]
],
"Slam City with Scottie Pippen (Disc 1) (Fingers) (Sega CD 32X)": [
    ["Slam City with Scottie Pippen (Disc 1) (Fingers) (Mega-CD 32X)", 1]
],
"Slam City with Scottie Pippen (Disc 2) (Juice) (Sega CD 32X)": [
    ["Slam City with Scottie Pippen (Disc 2) (Juice) (Mega-CD 32X)", 1]
],
"Slam City with Scottie Pippen (Disc 3) (Mad Dog) (Sega CD 32X)": [
    ["Slam City with Scottie Pippen (Disc 3) (Mad Dog) (Mega-CD 32X)", 1]
],
"Slam City with Scottie Pippen (Disc 4) (Smash) (Sega CD 32X)": [
    ["Slam City with Scottie Pippen (Disc 4) (Smash) (Mega-CD 32X)", 1]
]
```

Retool will then choose the appropriate superset for the region and implied
language order. For example, if a superset exists in the USA, but not Germany,
and the user sets Germany higher on their region priority than the USA:

* The original German title will be selected as the 1G1R title, _unless_
* The USA superset also supports German as a language, in which case it will
  be selected as the 1G1R title.

#### Special priorities: conditional boosts

The final priority is `0`, and is best thought of as a conditional boost. This
priority is useful in two situations:

1. Where a DVD version of a CD title exists.
1. Where a title from a region that's lower in the user's region order is
   superior to the one that's higher up.

In both situations, the `0` title is only selected if it supports the same
implied language as the title that would otherwise be selected.

This can be a bit mind-bending, so let's give an example of the first
situation, as would be laid out in the renames object:

```json
"XIII (Disc 1)": [
    ["XIII", 0]
],
"XIII (Disc 2)": [
    ["XIII", 0]
],
"XIII (Disc 3)": [
    ["XIII", 0]
],
"XIII (Disc 4)": [
    ["XIII", 0]
]
```

These short names capture a lot of titles from the dat in question:

SHORT NAMES   | FULL NAMES              |
--------------|-------------------------|
XIII (Disc 1) | XIII (USA) (En,Fr,Es) (Disc 1)|
XIII (Disc 1) | XIII (Europe) (En,Fr,De,Es,It) (Disc 1)|
XIII (Disc 1) | XIII (Italy) (En,Fr,De,Es,It) (Lato A) (Covermount)|
XIII (Disc 2) | XIII (USA) (En,Fr,Es) (Disc 2)|
XIII (Disc 2) | XIII (Europe) (En,Fr,De,Es,It) (Disc 2)|
XIII (Disc 3) | XIII (USA) (En,Fr,Es) (Disc 3)|
XIII (Disc 3) | XIII (Europe) (En,Fr,De,Es,It) (Disc 3)|
XIII (Disc 4) | XIII (USA) (En,Fr,Es) (Disc 4)|
XIII (Disc 4) | XIII (Europe) (En,Fr,De,Es,It) (Disc 4)|
XIII          | XIII (Europe) (Sold Out Software)|
XIII          | XIII (Poland) (Rerelease)|

In a region order that puts USA first, the USA discs wouldn't be selected by
Retool as the 1G1R title. Instead, _XIII (Europe) (Sold Out Software)_ would
become the 1G1R title.

How does this happen?

* _XIII (Europe) (Sold Out Software)_ and _XIII (Poland) (Rerelease)_ match
  the short name _XIII_, which is listed with a `0` priority.
* Titles with the Europe region and no specified languages have an implied
  language of English, whereas Poland's implied language is Polish.
* Because USA was first in the user's region order, then the implied language
  order ranks English first. Since both titles support English, the European
  DVD variant is selected instead of the USA's CDs, as it has a priority of `0`.

Let's take a look at the second situation &mdash; where a version of a title
from a region lower in a user's region order is better than the one that's
higher up.

Take _Fahrenheit_, the European counterpart of the USA's _Indigo Prophecy_.
It's generally considered to be superior because it isn't censored. But what if
the user sets USA as first in their region priority? Won't _Indigo Prophecy_ be
selected instead of _Fahrenheit_, even though both titles are in English?

We can address this with a priority of `0`.

```json
"Indigo Prophecy": [
    ["Fahrenheit", 0]
]
```

The short names in the previous example equate to the following full names:

SHORT NAMES | FULL NAMES            |
------------|-----------------------|
Fahrenheit  | Fahrenheit (Europe) (En,Fr,De,Es,It) |
Indigo Prophecy | Indigo Prophecy (USA) |

Because USA is set to first in the region order, English is also set to first in
the implied language order. As Fahrenheit explicitly supports English (En), it is
selected as the 1G1R title due to having a `0` priority.