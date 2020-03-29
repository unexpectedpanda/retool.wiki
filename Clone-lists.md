As Retool progresses through regions, clone lists are referenced. These
JSON files manually define parent/clone relationships, and are stored in the
`clonelists` subfolder, organized by system name. Retool looks at the contents
of the input dat's `<name>` tag, then looks for a match in the `clonelists`
folder to know what file to reference. If a file isn't found, then only
Retool's automatic parent/clone detection is used.

If you don't intend to add to clone lists yourself, you can ignore this
documentation.

## JSON files

Each clone list JSON file can contain up to six different top-level keys,
depending on what clone types exist for the input dat file. Not every JSON
file has or needs every key. The keys are as follows:

* [description](#the-description-object)
* [compilations](#the-compilations-array)
* [overrides](#the-overrides-object)
* [renames](#the-renames-object)
* [supersets](#the-supersets-object)
* [superset overrides](#the-superset-overrides-object)

If you're going to edit these files, you'll need to understand JSON, arrays,
objects, full names, short names, and how Retool interprets the clone lists.

## Full names and short names

A full name is a title as used by Redump. For example,
`Densha de Go! (Japan) (PlayStation the Best)`.

A short name is a title's full name, stripped of the following tags:

* Regions
* Languages
* Versions
* Revisions
* Dates
* (Alt) / (Alt [1-9])
* (OEM)
* (Hibaihin)
* (Rerelease)
* (Covermount)

It's also stripped of the following publisher/distributor tags:

* (Hit Squad)
* (Major Wave)
* (PlayStation the Best)
* (PlayStation 2 the Best)
* (Sold Out Extreme)
* (Sold Out Software)
* (Xplosiv)

The short name also [normalizes disc names](#disc-names), which you'll need to
pay attention to when adding titles to clone lists.

Here's an example of how real full names translate to short names.

FULL NAME              | SHORT NAME
-----------------------|----------------------------
Densha de Go! (Japan) (PlayStation the Best)   | Densha de Go!
Dragon Lore II - Il Cuore del Dragone (Italy) (Disco 3) (Rerelease)     | Dragon Lore II - Il Cuore del Dragone (Disc 3)
7th Guest, The (Europe) (Disc 2) (v1.2) (Alt 2) | 7th Guest, The (Disc 2)

Short names exist to make it easy to group together titles of the same name across
different regions, languages, and releases. Retool uses them to automatically
detect most clones. For clone lists though, short names are mainly useful
shorthand for not having to list every region that a clone belongs to, or every
language that it supports.

Let's take a look at a working example. To match the parent
_FIFA Soccer 10 (USA)_ to its clones, the code in the
[`renames` object](#the-renames-object) of a JSON clone list might look like
this:

```
 'FIFA Soccer 10': ['FIFA 10'],
```

Using `FIFA Soccer 10` as the parent short name (to the left of the colon),
Retool goes through the titles in the relevant Redump dat in region order. It
finds _FIFA Soccer 10 (USA)_ as the first full title that matches the short
name, and assigns it as the parent.

Retool then goes through the remaining titles in region order to find the longer
versions of the clone short name `FIFA 10` (to the right of the colon), and
discovers the following, all of which become clones of _FIFA Soccer 10 (USA)_:

* _FIFA 10 (Europe) (En,Pl,Ru,Cs,Hu)_
* _FIFA 10 (Europe) (Fr,De)_
* _FIFA 10 (Europe) (En,Sv,No,Da)_
* _FIFA 10 (Europe) (En,Es,It,Nl,Pt)_
* _FIFA 10 (Europe, Australia)_

### Disc names

During Retool's matching process, disc names are normalised. That is, all
disc variants like `(Disc A)`, `(Disco A)`, `(Disc 01)`, `(Disc I)`,
and `(Disco Uno)` become `(Disc 1)`, `(Disc 2)`, `(Disc 3)` and so on. While
this is great to help match titles automatically, it does mean that when you're
setting a clone's short name in clone lists, you'll need to manually change
non-standard disc names in the title to the normalisted name (for example,
`(Disco 1)` to `(Disc 1)`) to get a match.

## Objects and arrays in JSON files

### The `description` object

The `description` object isn't used by Retool. It contains useful at-a-glance
information so you know what file you're looking at, and when it was last
updated.

### The `compilations` array

If `-c` is set when running Retool, then the `compilations` array in the
relevant JSON file is referenced for compilation titles to remove. This
removal happens before any other parent/clone relationships are established.

#### When to add a compilation

Compilations should only be added to the `compilations` array if all their
titles are already in the current Redump set. Note that
[compilations and collections](Usage-and-options#compilations) aren't
considered the same thing.

#### Formatting compilations

When adding compilations, you must use the full name of titles, complete
with region, languages, and other tags. For example:

```
"compilations": [
    "King of Fighters 2000-2001, The (Europe)",
    "Shadow of the Colossus + Ico (Europe) (En,Fr,De,Es,It)"
]
```

Be aware that unlike the other JSON keys, `compilations` is an array, not
an object.

### The `overrides` object

Sometimes all the logic in the world still fails. Whether this is because a
title is named oddly, doesn't quite follow Redump's intended naming scheme,
or Retool itself screws up, the result is the same &mdash; you're going
to have to force an override.

The `overrides` object, along with the `superset overrides` object, is
referenced after all the other parent/clone operations have finished.

#### When to add an override

If you've added titles to the `renames` object, and Retool isn't making the
proper association, it's time to add the titles to the `overrides`
object.

As more titles get added to the `overrides` object, a pattern often emerges
and Retool can be updated to make the correct assignments automatically.

#### Formatting overrides

When adding overrides, you must use the full name of titles, complete with
regions, languages, and other tags. The parent is to the left of the colon,
its clones to the right inside an array.

For example:

```
"overrides": {
	"Silent Hill 2 (USA) (En,Ja) (v1.20)": [
		"Silent Hill 2 (Europe) (En,Ja,Fr,De,Es,It)",
		"Silent Hill 2 (Japan) (En,Ja)",
		"Silent Hill 2 (Korea) (En,Fr,De,Es,It)"
	],
	"Silent Hill 2 (USA) (En,Ja,Fr,De,Es,It) (v2.01)": [
		"Silent Hill 2 - Director's Cut (Europe) (En,Fr,De,Es,It)",
		"Silent Hill 2 - Saigo no Uta (Japan) (En,Ja)"
	],
	"Tales of Destiny 2 (Japan) (PlayStation 2 the Best)": [
		"Tales of Destiny 2 (Japan, Asia)",
    	"Tales of Destiny 2 (Korea)"
	]
}
```

### The `renames` object

The `renames` object is referenced to check if a parent title has different
names in other regions. For example, apart from the name,
_Dance Dance Revolution Ultramix 3 (USA)_ and
_Dancing Stage Unleashed 3 (Europe)_ are the same title, so the latter is
marked as a clone of the former using the `renames` object.

#### When to add a rename

The `rename` object is primarily used when Retool's automatic parent/clone
matching doesn't find a relationship. This covers the following scenarios:

1. When the same title has different names in different regions.
1. When there are multiple versions of the one title, but the title uses a
   non-standard versioning system.
1. When the title has multiple releases that support different operating
   systems. As a general rule, Retool's default clone lists select the release
   that supports the newest OS as the parent. For example,
   _7th Guest, The (USA) (Disc 1)_ is a DOS title, so
   _7th Guest, The (USA) (Disc 1) (Windows 95)_ is selected as the parent.
1. When the title has multiple releases on multiple media formats (for example,
   CD, DVD, and Blu-ray). As a general rule, Retool's default clone lists
   select the largest media format as the parent, taking available languages
   into account.

#### Formatting renames

When adding renames, you must use the short name of titles. The parent is
to the left of the colon, its clones to the right inside an array.

For example:

```
"renames": {
    "007 - From Russia with Love": [
        "007 - Russia yori Ai o Komete"
    ],
    "10.000 Bullets": [
        "Tsukiyo ni Saraba"
    ],
    "1945 I & II": [
        "Psikyo Shooting Collection Vol. 1 - Strikers 1945 I & II"
    ]
}
```

##### Excluding unintended matches: the _King's Field_ problem

While using short names has its benefits, it also has shortcomings.

For example, take the _King's Field_ problem. The first _King's Field_ was only
released in Japan. The second was named _King's Field II_ in Japan, but
_King's Field_ in Western countries, while the Japanese _King's Field III_
was called _King's Field II_ overseas. This means the parent/clone
relationship according to Retool's region ordering should be this:


PARENT                 | CLONES
-----------------------|----------------------------
King's Field (Japan)   | -
King's Field (USA)     | King's Field II (Japan)
King's Field II (USA)  | King's Field III (Japan)

Because of the sequel desync, however, What gets matched is completely
different.

PARENT                   | CLONES
-------------------------|----------------------------
King's Field (USA)       | King's Field (Japan)
King's Field II (USA)    | King's Field II (Japan)
King's Field III (Japan) |

Fixing this is a two step process.

###### Step one: excluding unintended matches for clones

First, let's look at `King's Field (USA)`. We want
`King's Field II (Japan)` to be assigned to it as a clone, but not
`King's Field II (USA)`. Here's how you do it.

```
'King's Field': [
    ['King's Field II', 'King's Field II (USA)'],
    'King's Field II (PlayStation the Best)'
    ],
```

You'll notice the first "clone" is actually an array, with a short name
of a title (`King's Field II`), then a full name (`King's Field II (USA)`).
This indicates that all titles that contain `King's Field II` should be a
clone of `King's Field`, except for `King's Field II (USA)`. You can add as
many excluded titles as you like &mdash; anything after the [0] position in
the array is considered an exclusion title.

###### Step two: excluding unintended matches for parents

Now we need to rescue `King's Field (Japan)`, so it's not marked as a clone of
`King's Field (USA)`. It's as simple as adding another entry to the list.

```
'King's Field': [
    ['King's Field', 'King's Field (Japan)'],
    ['King's Field II', 'King's Field II (USA)'],
    'King's Field II (PlayStation the Best)'
    ],
```

Notice that the first entry in the first array has the same name as the parent
(`King's Field`), then a full name (`King's Field (Japan)`). This removes
`King's Field (Japan)` from clone processing altogether, and adds it back
in as a parent after all the clone processing has finished.

At this stage,  if you want to take multiple titles out of clone processing that
have the same short name as the parent, you'll need to make multiple entries, as
per the example below:

```
'Motor Toon Grand Prix': [
    ['Motor Toon Grand Prix', 'Motor Toon Grand Prix (Japan)'],
    ['Motor Toon Grand Prix', 'Motor Toon Grand Prix (Japan) (Rev 1)'],
    'Motor Toon Grand Prix 2',
    'Motor Toon Grand Prix 2 (Disc 1)',
    'Motor Toon Grand Prix 2 (Disc 2) (Taisen Sen'you Disc)',
    'Motor Toon Grand Prix - USA Edition',
    ],
```

### The `supersets` object

If `-s` is set when running Retool, then the `supersets` object is referenced.
This matches original titles to their supersets, like game of the year editions,
special editions, and so on. Supersets are processed after renames.

#### When to add a superset

Whenever a newer, or expanded version of a title exists in Redump, in addition
to the original. Note that some game of the year, special, and collectors
editions don't differ from the original title &mdash; some were just
repackaged with patches already applied, while others were released at the same
time as the original but with extra physical goodies. In these cases, they
should be set as the parent in the `renames` object, not as a superset.

As a general rule, Retool's default clone lists assume there can only be one
superset &mdash; so if a collector's edition has more content than a game of
the year edition, then the game of the year edition becomes a clone of the
collector's edition.

Make sure to read more about [traps](Usage-and-options#traps) and
[exclusions](Usage-and-options#superset-exclusions) when adding supersets.

#### Formatting supersets

When adding supersets, you must use the short name of titles. The parent is
to the left of the colon, its clones to the right inside an array.

```
"supersets": {
    "3 nen B gumi Kinpachi Sensei - Densetsu no Kyoudan ni Tate! Kanzenban": [
        "3 nen B gumi Kinpachi Sensei - Densetsu no Kyoudan ni Tate!"
    ],
    "Anubis - Zone of the Enders - Special Edition (Shokai Genteiban)": [
        "Anubis - Zone of the Enders - Special Edition",
        "Anubis - Zone of the Enders"
    ]
}
```

There's a trap here &mdash; if you add a title as a superset, but the original
title has clones associated with it in the `renames` object, you must also list
those clones under the superset in the `supersets` object.

### The `superset overrides` object

The `superset overrides` object performs the same function as the overrides
object, but specifically for when the superset (`-s`) option is set. It
follows the same formatting and rules as the `superset` object.