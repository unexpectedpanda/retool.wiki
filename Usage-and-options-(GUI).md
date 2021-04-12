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
   only one Canadian title that is French only.
4. UK titles are in English and 50Hz.
5. Australian titles are in English and 50Hz.
6. Singapore is near the top because all of its titles in the Redump database
   include English.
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

#### Add-ons

Any title with the category of _Add-Ons_ in the input dat. This usually covers
expansion packs and additional materials for titles.

#### Applications

Any title with the category of _Applications_ in the input dat, or that contains
the following text is excluded from the output dat:

* _(Program)_
* _(Test Program)_
* _Check Program_
* _Sample Program_

#### Audio

Any title with the category of _Audio_ in the input dat will be excluded from
the output dat. Some of these titles might be used as soundtracks for games.

#### Bad dumps

Any title containing the text _[b]_ in the input dat is excluded from the output
dat.

#### BIOS

Any title with the category of _Console_ in the input dat, or that contains the
following text is excluded from the output dat:

* _[BIOS]_
* _(Enhancement Chip)_

#### Bonus discs

Any title with the category of _Bonus Discs_ in the input dat. This usually
covers expansion packs and additional materials for titles. These could be
anything other than the main title content, like patches, manuals, collector
discs, or otherwise.

#### Coverdiscs

Any title with the category of _Coverdisc_ in the input dat is excluded from the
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

Any title with the category of _Educational_ in the input dat is excluded from
the output dat.

#### Manuals

Any title containing the text _(Manual)_ is excluded from the output dat.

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

Any title containing the text _Game Boy Advance Video_ or with the category of
_Video_ in the input dat will be excluded from the output dat.

### Modes

![The modes tab in Retool](images/modes.png)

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

