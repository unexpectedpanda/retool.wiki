**Using Retool CLI? [Read the CLI version of this document](Usage-and-options-(CLI)).**

---

Retool GUI is designed to be as straightforward as possible. You run it either
by double clicking `retool-gui.exe` if you've
[downloaded the latest binary version](https://github.com/unexpectedpanda/retool#for-windows-users-only-familiar-with-graphical-interfaces), or from the
command line with Python:

```shell
python retool-gui.py
```

On systems that have both Python 2 and 3 installed, you might need to run
`python3` instead of `python`.

Alternatively, your system might be configured to run the py file directly:

```shell
retool-gui.py
```

The first time you run Retool GUI, you'll want to
[check for clone list updates](#updates).


## Retool GUI features

What follows is an explanation of each of the features in Retool GUI.

### Updates

![The update option in the File menu](images/updates.png)

Download the latest updates for clone lists and metadata, for more accurate 1G1R
selection. You'll still need to update Retool itself manually by downloading it
from this repository. It's a good idea to keep Retool up to date, as how it
interprets the clone lists will change over time.

### File selection

![The file selection section of Retool](images/file-selection.png)

#### Choose single dat

Open one dat file for processing.

You also have to do this if you want to set or edit a system [custom filter](Custom-filters-(GUI))
for that dat.

#### Choose folder of dats

Open an entire folder filled with dats for processing. Non-recursive.

#### Choose output folder

Retool GUI needs to know where you want the output dat stored. A new dat file is
generated, the original file isn't altered.

### Regions

![The region selection boxes in Retool](images/regions.png)

Move the regions you want from the **Available regions** list to the
**Filter by these regions** list. To do so, select the region of your choice,
then use the right or left arrow to move the selected region between lists.

You can select multiple regions by holding down the CTRL key on your keyboard,
and clicking individual regions in any order. You can also select a group of
regions that are next to each other by clicking a region, holding down the SHIFT
key, then clicking another region below or above.

The double right arrow button moves all remaining regions in the
**Available regions** list to the end of the **Filter by these regions** list.
The double left button moves all regions back to the **Available regions** list.

Priority matters for regions, so to change the order in the
**Filter by these regions** list, select a region, then use the up and down
arrow buttons to move it.

#### Use suggested region order for English speakers

This button provides a region order that includes all regions, but with a
priority tilted towards English speakers and 60Hz territories. Some choices
might look odd at first glance, so here's the reasoning:

1. USA tends to be the original version of most titles, always includes English,
   and runs at 60Hz for older consoles.
2. World usually indicates a title that serviced USA, Japan, and Europe, and
   should be 60Hz for older consoles.
3. Canadian titles are in English and 60Hz. At the time of writing there was
   only one Canadian title that was French only.
4. UK titles are in English and 50Hz.
5. Australian titles are in English and 50Hz.
6. Thailand and Singapore are near the top because all of their titles in the
   Redump database include English.
7. Europe is as far down as it is because there are plenty of non-English
   European games, and it runs at 50Hz.

The order then progresses through Asian regions that are likely to have English
versions, with Japan boosted up here as it's a hugely important region for video
games. It's then followed by regions that predominantly speak these languages:
Spanish, Portuguese, French, German, Italian, and Chinese. The remaining regions
are based on how many titles each has in the Redump database.

If you're looking to have an English only set, in addition to the region order
make sure in the **Languages** tab to move **English** to the
**Filter by these languages** field. If you do this, you might want to move
Japan above UK, just in case you can get a 60Hz English supporting title instead
of a 50Hz one.

### Languages

![The language selection boxes in Retool](images/languages.png)

By default, Retool includes all languages. You can filter by language by moving
languages from the **Available languages** list to the
**Filter by these languages** list. The arrow buttons function in the same way
as they do for [regions](#regions).

Titles with a region of "Unknown" will be included no matter which language you
filter by. If titles in the following regions don't have languages specified,
they will be included if you select any of their respective languages:

- **Asia** &mdash; English, Chinese, Japanese
- **Hong Kong, Taiwan** &mdash; Chinese, English
- **Latin America** &mdash; Spanish, Portuguese
- **South Africa** &mdash; Afrikaans, English
- **Switzerland** &mdash; German, French, Italian
- **Ukraine** &mdash; Ukranian, Russian


### Exclusions

![The exclusions tab in Retool](images/exclusions.png)

Specific types of titles you can exclude from your output dat.

#### Applications

Any title with the category of _Applications_ in the input dat, or that contains
the following text is excluded from the output dat:

* _(Program)_
* _(Test Program)_

#### Audio

Any title with a category of _Audio_ in the input dat will be excluded from the
output dat. Some of these titles might be used as soundtracks for games.

#### Bad dumps

Any title containing the text _[b]_ in the input dat is excluded from the output
dat.

#### BIOS

Any title containing the text _[BIOS]_, or the category _Console_ in the input
dat is excluded from the output dat.

#### Compilations

Any compilations found in the input dat are excluded from the output dat.

There are a lot of grey areas in defining what a compilation is. For the most
part, Retool adheres to the following guidelines:

* Compilations are discs that include multiple titles that aren't part of the
  same game series. For example, _Project-X & Ultimate Body Blows_ is a
  compilation, but _Ico & Shadow of the Colossus Collection, The_, is not.
* If a compilation features a unique game that isn't already in the dat for the
  same country, the compilation is kept.
* If a disc features full games, demos, and utilities, and all the full
  games are already accounted for in the same country, it's considered a
  compilation. If it only features one full game, it's considered a clone.
  Content that isn't a full game is ignored.

The following are not considered compilations:

* Collections &mdash; As a general rule, collections tend to include the latest
  versions of a series of games. For example,
  _Assassin's Creed - Ezio Trilogy_ includes _Assassin's Creed II_,
  _Assassin's Creed - Brotherhood_, _Assassin's Creed - Revelations_, and some
  DLC. If a collection only contains the original release of its games, not the
  expanded editions (for example, _Assassin's Creed - Heritage Collection_
  doesn't include the _Assassin's Creed II - Game of the Year_ DLC), then it is
  demoted to a compilation, and the original, newer titles are kept instead.
* Demos &mdash; Demo compilations aren't excluded with `-c`, but will be
  excluded if you set `-d`.

#### Coverdiscs

Any title with a category of _Coverdisc_ in the input dat is excluded from the
output dat.

#### Demos and samples

Any title with the category of _Demos_ in the input dat is excluded from the
output dat. Titles that contain the following text are also excluded:

* _(@barai)_
* _(Demo [0-9])_
* _(Sample [0-9])_
* _(Taikenban)_
* _Trial Edition_

This is because Redump sometimes misses adding demos to the
_Demos_ category, or adds them to another category that takes priority like
_Bonus Discs_. No-Intro also doesn't use categories in their dats, so
it has to be implied from the title.

#### Educational

Any title with a category of _Educational_ in the input dat is excluded from the
output dat.

#### Multimedia

Any title with a category of _Multimedia_ in the input dat is excluded from the
output dat. These titles might include games.

#### Pirate

Any title containing the text _(Pirate)_ is excluded from the output dat.

#### Preproduction

Any title with the category of _Preproduction_ in the input dat, or that contains
the following text is excluded from the output dat:

* _(Alpha [0-99])_
* _(Beta [0-99])_
* _(Pre-production)_
* _(Proto [0-99])_
* _(Review Code)_

#### Promotional

Any title that contains the following text in the input dat is excluded from the
output dat:

* _(Promo)_
* _EPK_
* _Press Kit_

#### Unlicensed

Any title containing the text _(Unl)_ is excluded from the output dat.

#### Video

Any title with a category of _Video_ in the input dat will be excluded from the
output dat.

### Modes

![The modes tab in Retool](images/modes.png)

#### Supersets replace standard editions

Supersets include game of the year editions, special editions, expansions and
refinements of the original title (for example, _Ninja Gaiden Black_ compared
to _Ninja Gaiden_), 32X versions of Sega CD games, and collections.

By default, Retool considers supersets to be different games to their
original counterparts. Setting this option overrides that and makes the superset
title the parent of the original title. For example,
_Elder Scrolls III, The - Morrowind - Game of the Year Edition_ would become
the parent of _Elder Scrolls III, The - Morrowind_.

##### Traps
Not everything marked as an "edition" is a superset.

At a certain point in history, "game of the year" or "gold" editions were just
patched up versions of the original title with no extras. Additionally, there
are plenty of "special" or "collector" editions of games where the game itself
is identical to the regular release. In these cases, the "editions" have been
set as the default parent, without the need for the `-s` option.

Also at a certain point in time, there were "limited" or "special" editions
that were actually the demo version of the game &mdash; making them truly
"limited" and "special".

##### Superset exclusions

* Fighting games that have received rebalancing are excluded from supersets.
  There's such strong preferences for different versions, it's worth keeping
  them all. This means that _Virtua Fighter Remix_ on Saturn is a superset, as
  it's just a bug fixed, visually enhanced version of _Virtua Fighter_.
  _Street Fighter II: Champion Edition_ on the other hand is not a superset of
  _Street Fighter II_, as in addition to the new playable characters, the
  gameplay has changed due to rebalancing.

#### Titles ripped from modern platform rereleases replace standard editions

New systems often have rereleases of titles that are literally ROMs running
in an emulator. No-Intro often adds these newer titles to the original platform
they came from. For example, they might add Wii Virtual Console titles to the
SNES dat, because it's technically a SNES game.

By default, Retool favors titles from the original system, not those ripped from
modern platform rereleases. It does this because emulators often won't play
these rereleases.

To change this and choose the modern rereleases instead, select this checkbox.

#### Output dat in legacy parent/clone format

When you select this checkbox, Retool exports a dat with parent/clone
relationships intact. You shouldn't use this dat with dat managers. It's
purely for use with Clonerel, and for analyzing how title relationships change
as Redump and No-Intro update their databases via diffing in an IDE. Basically,
unless you're updating clone lists, leave this option alone, and just use
Retool's standard output.

#### Disable custom global and system filters

Ignore user-defined [global and system filters](Custom-filters-(GUI)).

#### Also output lists of what titles have been kept and removed

Generates a pair of text files that list what titles have been kept, removed,
and identified as clones by Retool for the current dat.

#### Also output a list of just the 1G1R title names

A list with each selected 1G1R title per line. You can optionally add a prefix
and suffix to each line. If you start the prefix with http://, https://, or
ftp://, each line is URL encoded.


### Custom global and system filters

[Learn more about custom global and system filters](Custom-filters-(GUI)).


