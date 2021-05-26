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

You can update clone lists from the GUI using the **File** menu, by running
`updateclonelists.py`, or by downloading them yourself from this repository.

Note that sometimes clone list functionality needs to be changed to support
new features. To ensure things work as intended, make sure you're always running
the latest version of Retool.


## Editing and creating clone lists

If you're going to edit or create clone lists, you'll need to understand JSON,
arrays, objects, [full names](/unexpectedpanda/retool/wiki/Terminology#short-names),
[short names](/unexpectedpanda/retool/wiki/Terminology#short-names),
[tag free names](/unexpectedpanda/retool/wiki/Terminology#tag-free-names),
[implied langugages](/unexpectedpanda/retool/wiki/Terminology#implied-languages), and
[how Retool chooses a parent](/unexpectedpanda/retool/wiki/How-Retool-chooses-a-parent).

Each clone list JSON file contains different top-level keys that determine how
Retool behaves for the related input dat. Not every JSON file has or needs every
key. The keys are as follows:

* [description](#description)
* [categories](#categories)
* [overrides](#overrides)
* [removes](#compilations)
* [renames](#renames)

### Description

The `description` key holds information related to the clone list itself. This
includes the system name, the last time the file was updated, and the
`minimum version` parameter. The latter is the only parameter used by Retool.
It's used to determine if a higher version of Retool is needed for the clone
list to work as intended.

### Categories

The `categories` key specifies titles that should have their categories
reassigned. Since No-Intro doesn't add categories to their dat, and Redump only
lists one category, sometimes more manual work needs to be done to allow more
accurate filtering.

Category reassignment looks something like the following example:

```json
"categories": {
		"Make My Video - INXS (USA) (Beta)": {
			"match": "full",
			"categories": ["Multimedia", "Preproduction"]
		},
		"Make My Video - Marky Mark and the Funky Bunch (USA) (Beta)": {
			"match": "full",
			"categories": ["Multimedia", "Preproduction"]
		}
	}
```

The format is as follows:

```json
"categories": {
    "<TITLE TO REASSIGN>": {
        "match": "<EITHER full, tag free, or short>",
        "categories": ["<CATEGORY 1>", "<CATEGORY 2>"]
    }
}
```

The `match` parameter determines whether the key will be matched against the
`full`, `tag free`, or `short` name of the title. If `match` isn't
specified, the title is matched against its tag free name.

The `categories` parameter is a list that features the new category assignment
for the title.

### Overrides

Titles in the `overrides` key are manually assigned different groups and short
names, circumventing how Retool would ordinarily group titles together. This is
particularly useful to work around the problem where games have the same name,
but are entirely different in content.

For example, Japan's _King's Field_ was never released in the USA.
_King's Field_ in the USA is known as _King's Field II_ in Japan.

To get around this, we can assign _King's Field (Japan)_ a unique short name,
to stop it being grouped automatically with _King's Field (USA)_.

An override looks something like the following example:

```json
"overrides": {
    "King's Field (Japan)": {
        "new group": "King's Field (Japan)"
    }
}
```

The format is as follows:

```json
"overrides": {
    "<TITLE TO OVERRIDE>": {
        "new group": "<GROUP TO ASSIGN TO>",
        "match": "<EITHER full OR tag free>"
    }
}
```

The `new group` parameter determines the group and short name that will be
assigned to the title. The `match` parameter determines whether the key will be
matched against the `full` or `tag free` name of the title. If `match` isn't
specified, the title is matched against its tag free name.

You can also force Retool to match a title with another title in the dat file
by setting the new group to the same as other title's group:

```json
"Silent Hill 2 (USA) (En,Ja,Fr,De,Es,It) (v2.01)": {
    "new group": "Silent Hill 2 - Director's Cut",
    "match": "full"
}
```

In the previous example, this particular version of _Silent Hill 2_ will now be
grouped with _Silent Hill 2 - Director's Cut_, instead of the other
_Silent Hill 2_ titles.

#### Conditional overrides

Conditional overrides also live in the `overrides` key, and only happen when a
specific region is ordered higher than another in `user-config.yaml`. Those
regions are set using the `condition` parameter.

In the following example, When the `region` Japan is set `higher than` Europe,
_Dragon Blaze (Europe)_ and _Sol Divide (Europe)_ are grouped with
_Psikyo Shooting Collection Vol. 3 - Sol Divide & Dragon Blaze (Japan)_.
However, if Europe is higher than Japan, then
_Psikyo Shooting Collection Vol. 3 - Sol Divide & Dragon Blaze (Japan)_ is
grouped with _Dragon Blaze (Europe)_, and _Sol Divide (Europe)_ is left alone.

It's rare to use a conditional override, and often they're used to make sure
there aren't any clashes when exporting in a [legacy parent/clone format](/unexpectedpanda/retool/wiki/Usage-and-options#export-in-legacy-parentclone-dat-form), or to
manage difficult 1G1R situations with cross-region compilations.


```json
"overrides": {
    "Dragon Blaze (Europe)": {
        "new group": "Psikyo Shooting Collection Vol. 3 - Sol Divide & Dragon Blaze",
        "condition": {
            "region": ["Japan"],
            "higher than": ["Europe"]
        }
    },
    "Sol Divide (Europe)": {
        "new group": "Psikyo Shooting Collection Vol. 3 - Sol Divide & Dragon Blaze",
        "condition": {
            "region": ["Japan"],
            "higher than": ["Europe"]
        }
    },
    "Psikyo Shooting Collection Vol. 3 - Sol Divide & Dragon Blaze (Japan)": {
        "new group": "Dragon Blaze",
        "condition": {
            "region": ["Europe"],
            "higher than": ["Japan"]
        }
    }
}
```

You can also assign an `else group` to a conditional override &mdash; the title
will be assigned to this group if the condition isn't true.

```json
"overrides": {
    "Tomb Raider III - Adventures of Lara Croft (Japan) (Disc 1) (Japanese Version)": {
        "new group": "Tomb Raider III - Adventures of Lara Croft (Disc 1) (Japanese Version)",
        "condition": {
            "region": ["Japan", "Asia"],
            "higher than": ["USA", "Europe", "Germany", "Italy", "Spain", "France"],
            "else group": "Tomb Raider III - Adventures of Lara Croft"
        }
    }
}
```


### Removes

The `removes` key lists all titles to not include in the output dat for that
particular system.

Mostly it's useful for when compilations make 1G1R choices tricky. Whether that
means removing a compilation in favor of its individual titles, or individual
titles in favor of the compilation is entirely dependent on the situation.

```json
"removes": {
    "King of Fighters 2000-2001, The (Europe)": {}
}
```

By default, removes are matched against the `tag free` name of a title. Use the
`match` parameter to override this to use the `full` or `short` name instead.

```json
"King of Fighters 2000-2001, The (Europe)": {
    "match": "full"
}
```

### Renames

The `renames` key is the workhorse of the clone lists &mdash; this is where all
the different regional names and variations for titles are stored, grouping
titles together that Retool would otherwise miss.

Renames exclusively use short names, and are specified in the following format:

```json
"renames": {
    "007 - From Russia with Love": [
        ["007 - Russia yori Ai o Komete", 1]
    ]
}
```

Here we've grouped the Japanese version of the title,
_007 - Russia yori Ai o Komete_, with the rest of the titles from around the
world named _007 - From Russia with Love_. This means all the following titles
are grouped together:

FULL NAMES                                                  | SHORT NAMES
------------------------------------------------------------|------------------------------
007 - From Russia with Love (Europe) (En,Fr,De,Es,It,Nl,Sv) | 007 - From Russia with Love
007 - From Russia with Love (USA)                           | 007 - From Russia with Love
007 - Russia yori Ai o Komete (Japan)                       | 007 - Russia yori Ai o Komete

As a rule of thumb, set the key of the group to the USA, European, or Japanese
title, in that order. Where those regions don't exist, use the region order as
specified in the `default_region_order` key in `internal-config.json` to guide
you.

#### Priorities

The `1` at the end of the array containing _007 - Russia yori Ai o Komete_
is that title's priority amongst the group. A priority is a number from
1&ndash;10, where 1 is the highest.

The key title for a group is automatically set to priority 1. For the most part,
you'll usually be setting the remaining priorities also to 1 &mdash; this means
a title is equal priority with the title in the key, and what title gets
selected as the 1G1R title will depend on the user's region order and other
settings.

You'll only need to use priorities 2&ndash;10 if a single region contains
multiple versions of a title with different names. In this case, priority
ordering comes into play.

In the following example, Germany has two versions of
_Alone in the Dark - The New Nightmare (Disc 1)_.

FULL NAMES                                                         | SHORT NAMES
-------------------------------------------------------------------|------------------------------
Alone in the Dark - The New Nightmare (Europe) (Disc 1)            | Alone in the Dark - The New Nightmare (Disc 1)
Alone in the Dark - The New Nightmare (Germany) (Disc 1)           | Alone in the Dark - The New Nightmare (Disc 1)
Alone in the Dark - The New Nightmare (Italy) (Disc 1) (Rerelease) | Alone in the Dark - The New Nightmare (Disc 1)
Alone in the Dark - The New Nightmare (Japan) (Disc 1)             | Alone in the Dark - The New Nightmare (Disc 1)
Alone in the Dark - The New Nightmare (USA) (Disc 1)               | Alone in the Dark - The New Nightmare (Disc 1)
PC Games DVD 08-2005 (Germany) (Seite 1) (Daten-Bereich)           | PC Games DVD 08-2005 (Disc 1) (Daten-Bereich)


The first is automatically picked up by Retool, as it has the same short name as
the USA version and others in the dat file:
_Alone in the Dark - The New Nightmare (Disc 1)_. The second version, however,
comes from a German coverdisc: _PC Games DVD 08-2005 (Disc 1) (Daten-Bereich)_.
To make sure we get the retail German version and not the coverdisc if the user
selects Germany as a high region priority, the coverdisc is set to priority 2.

```json
"Alone in the Dark - The New Nightmare (Disc 1)": [
    ["PC Games DVD 08-2005 (Disc 1) (Daten-Bereich)", 2]
]
```

#### Special priority: 0

When you set a priority of `0`, it effectively works as a conditional boost.
Here are the situations where the use of a `0` priority is valid:

1. DVD titles that were previously distributed as multiple CDs.
1. Compilations or titles that include multiple titles that were otherwise
   released separately.
1. Titles from a specific region that are superior to the same title from other
   regions. For example, one region might have received a game of the year
   edition, extra content, or be uncensored compared to other regions.

In these situations, the `0` title becomes the 1G1R title for the group _only_
if it supports the same implied language as the title that would otherwise be
selected. So if USA was your top region, for example, a `0` priority title from
another region would only become the 1G1R title if it also supported English,
otherwise it would become a clone.

> An exception exists for Mega CD and Sega CD, where Sega CD 32X and Mega CD 32X
> are assigned as `0` titles. In this case, if Europe is higher than USA, the
> Mega CD 32X version will be selected. If USA is higher than Europe, the Sega
> CD 32X version will be selected.

This can be a bit mind-bending, so let's take a look at a few examples.

##### Example 1

Say you have the title _XIII_, which was released on both DVD and CD. You want
to preference the DVD release over the CD release, as _XIII_ came spread across
four CDs, and that's a pain to manage.

The dat contains the following versions of _XIII_, which we can break down into
full names and their short name equivalents:

FULL NAMES                                          | SHORT NAMES
----------------------------------------------------|--------------
XIII (USA) (En,Fr,Es) (Disc 1)                      | XIII (Disc 1)
XIII (Europe) (En,Fr,De,Es,It) (Disc 1)             | XIII (Disc 1)
XIII (Italy) (En,Fr,De,Es,It) (Lato A) (Covermount) | XIII (Disc 1)
XIII (USA) (En,Fr,Es) (Disc 2)                      | XIII (Disc 2)
XIII (Europe) (En,Fr,De,Es,It) (Disc 2)             | XIII (Disc 2)
XIII (USA) (En,Fr,Es) (Disc 3)                      | XIII (Disc 3)
XIII (Europe) (En,Fr,De,Es,It) (Disc 3)             | XIII (Disc 3)
XIII (USA) (En,Fr,Es) (Disc 4)                      | XIII (Disc 4)
XIII (Europe) (En,Fr,De,Es,It) (Disc 4)             | XIII (Disc 4)
XIII (Europe) (Sold Out Software)                   | XIII
XIII (Poland) (Rerelease)                           | XIII

We can see that the DVD releases are all just called _XIII_, whereas the CD
releases all have _(Disc #)_ appended to them according to their short names. To
preference the DVD release, we set it as a 0 priority to _all_ of the different
disc variants:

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

In a region order that puts USA first and Europe second, the USA discs wouldn't
be selected by Retool as the 1G1R title with this in the clone list. Instead,
_XIII (Europe) (Sold Out Software)_ would become the 1G1R title.

How does this happen?

* _XIII (Europe) (Sold Out Software)_ and _XIII (Poland) (Rerelease)_ match
  the short name _XIII_, which is listed with a `0` priority.
* Titles with the Europe region and no specified languages have an implied
  language of English, whereas Poland's implied language is Polish.
* Because USA was first in the user's region order, then the implied language
  order ranks English first. Since both titles support English, the European
  DVD variant is selected instead of the USA's CDs, as it has a priority of `0`.

##### Example 2

Take these titles on TurboGrafx 16:

FULL NAMES               | SHORT NAMES
-------------------------|------------
R-Type (USA)             | R-Type
R-Type I (Japan)         | R-Type I
R-Type II (Japan)        | R-Type II
R-Type II (Japan) (v1.1) | R-Type II

In Japan, _R-Type_ was spread across two HuCards as _R-Type I_ and _R-Type II_.
In the USA, the entire game was on a single HuCard as just _R-Type_.

As the USA version is only in English, and the Japanese version is only in
Japanese, we can use a `0` priority to accomodate both a region order where USA
is higher than Japan, and vice versa.

```json
"R-Type I": [
    ["R-Type", 0]
],
"R-Type II": [
    ["R-Type", 0]
]
```

Here, if USA is above Japan, only _R-Type (USA)_ ends up in the final output
dat. If Japan is above USA, both _R-Type I (Japan)_ and
_R-Type II (Japan) (v1.1)_ get selected, while _R-Type (USA)_ is removed.

##### Example 3

Let's take a look at the situation where a version of a title from a region
lower in a user's region order is better than the one that's higher up.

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

FULL NAMES                           | SHORT NAMES
-------------------------------------|----------------
Fahrenheit (Europe) (En,Fr,De,Es,It) | Fahrenheit
Indigo Prophecy (USA)                | Indigo Prophecy

Because USA is set to first in the region order, English is also set to first in
the implied language order. As Fahrenheit explicitly supports English (En), it
is selected as the 1G1R title due to having a `0` priority.