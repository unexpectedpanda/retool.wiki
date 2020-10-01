Retool comes in two flavours: GUI and CLI. To run the GUI, you use
`retool-gui.py`. What follows is instructions on how to use the
CLI version, `retool.py`.

Retool uses the following syntax:

```shell
python retool.py <input dat/folder> <options>
```

Alternatively, your system might be configured to run the py file directly:

```shell
retool.py <input dat/folder> <options>
```

A new dat file is automatically generated, the original file isn't altered.

Edit the `user-config.yaml` file to set region order and filter languages.
Remove languages or regions by adding a `#` to the beginning of the relevant
line to comment it out.


## The user-config.yaml file

The `user-config.yaml` file determines the region order that Retool processes
dat files in, from most to least important. In the `region order` section of
the file, you can change the order, or comment out regions by adding a `#` to
the beginning of the line they're on so they're not included.

The file also contains a `language filter` section. When you set the `-l`
option in Retool, this section is referenced and Retool will only include
titles that contain the languages listed there. The order doesn't matter here,
just the content. Comment out languages you don't want to include by adding a
`#` to the beginning of the line. You can't process a dat file only by
languages &mdash; you must also set a region order.

Titles with a region of "Unknown" will be included no matter which language you
filter by. If titles in the following regions don't have languages specified,
they will be included if you select any of their respective languages:

- **Asia** &mdash; English, Chinese, Japanese
- **Hong Kong, Taiwan** &mdash; Chinese, English
- **Latin America** &mdash; Spanish, Portuguese
- **South Africa** &mdash; Afrikaans, English
- **Switzerland** &mdash; German, French, Italian
- **Ukraine** &mdash; Ukranian, Russian


## Options

* `-o <output folder>` Set an output folder
  (for use with Clonerel, [not dat managers](/unexpectedpanda/retool/wiki/Usage-and-options#export-in-legacy-parentclone-dat-form))
* `--log` Also export a list of what titles have been kept and removed in the
  output dat
* `--errors` Verbose mode: report clone list errors
* `-x` Export dat in legacy parent/clone format
* `-g` Enable most filters (-bcdefmrs)
* `-l` Filter by languages using a list (see `user-config.yaml`)
* `-s` Enable supersets: special editions, game of the year
  editions, and collections replace standard editions
* `-a` Exclude applications
* `-b` Exclude bad dumps
* `-c` Exclude compilations with no unique titles
* `-d` Exclude demos and samples
* `-e` Exclude educational titles
* `-f` Exclude coverdiscs
* `-m` Exclude multimedia titles
* `-n` Exclude pirate titles
* `-p` Exclude preproduction titles (alphas, betas, prototypes)
* `-r` Exclude promotional titles
* `-u` Exclude unlicensed titles

### More options information

There are nuances to each of the options you should be aware of before using
them.

#### Filter languages

The `user-config.yaml` file contains a `language filter` section. When you set
the `-l` option in Retool, this section is referenced and Retool will only
include titles that contain the languages listed there. The order doesn't
matter here, just the content. Comment out languages you don't want to include
by adding a `#` to the beginning of the line. You can't process a dat file only
by languages -- you must also set a region order.

Titles with a region of "Unknown" will be included no matter which language you
filter by. If titles in the following regions don't have languages specified,
they will be included if you select any of their respective languages:

- **Asia** &mdash; English, Chinese, Japanese
- **Hong Kong, Taiwan** &mdash; Chinese, English
- **Latin America** &mdash; Spanish, Portuguese
- **South Africa** &mdash; Afrikaans, English
- **Switzerland** &mdash; German, French, Italian
- **Ukraine** &mdash; Ukranian, Russian

#### Export in legacy parent/clone dat form

When you set the `-x` option, Retool exports a dat with parent/clone
relationships intact. You shouldn't use this dat with dat managers. It's
purely for use with Clonerel, and for analyzing how title relationships change
as Redump and No-Intro update their databases via diffing in an IDE. Basically,
unless you're updating clone lists, leave this option alone.

Why not use a parent/clone dat with a dat manager? Usually, parent/clone dats
help dat managers like CLRMAMEPro to create 1G1R sets. After loading the dat
into the dat manager, you set your desired regions and region order, and
whether or not to filter languages (assuming the dat has `<release>` tags
properly set up -- something which is vanishingly rare). You then trust the
dat manager to choose the perfect parent title for you from your favorite
region, discarding the clones from other regions.

Dat managers don't have a concept of title priority though. For example,
what happens when there are two copies of the same title from the same region,
but they have different names? Or different version numbers? Which title does
the dat manager choose then?

Retool figures this out for you. It even identifies the languages of each
title by using multiple sources -- the implied language spoken in the region
the title is from, languages explicitly listed in the title's filename, and
languages listed on Redump's website, which aren't always included in
filenames. After you set up `user-config.yaml` to your liking, Retool's
standard output is already 1G1R, meaning you don't need to select regions
or languages in your dat manager.

Moral of the story? Don't use `-x` dats in a dat manager. Just use the
standard output.

### Bad dumps

When you set the `-b` option, any title containing the text `[b]` in the
input dat is removed from the output dat.

#### Demos

When you set the `-d` option, any title with the category of _Demos_ in the
input dat is removed from the output dat. Titles that contain the
following text are also removed:

* _(@barai)_
* _(Demo)_
* _(Sample)_
* _(Taikenban)_
* _Trial Edition_

This is because Redump sometimes misses adding demos to the
_Demos_ category, or adds them to another category that takes priority like
_Bonus Discs_. No-Intro also doesn't use categories in their dats, so
it has to be implied from the title.

#### Compilations

When you set the `-c` option, compilations found in the input dat are removed
from the output dat.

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
* Demos &mdash; Demo compilations aren't removed with `-c`, but will be
  removed if you set `-d`.

#### Promotional titles

When you set the `-r` option, titles that contain the following text in the
input dat are removed from the output dat:

* _(Promo)_
* _EPK_
* _Press Kit_

#### Supersets

Supersets include game of the year editions, special editions, expansions and
refinements of the original title (for example, _Ninja Gaiden Black_ compared
to _Ninja Gaiden_), 32X versions of Sega CD games, and collections.

By default, Retool considers supersets to be different games to their
original counterparts. Setting the `-s` option overrides that and makes the
superset title the parent of the original title. For example,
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
that were actually the demo version of the game -- making them truly "limited"
and "special".

##### Superset exclusions

* Fighting games that have received rebalancing are excluded from supersets.
  There's such strong preferences for different versions, it's worth keeping
  them all. This means that _Virtua Fighter Remix_ on Saturn is a superset, as
  it's just a bug fixed, visually enhanced version of _Virtua Fighter_.
  _Street Fighter II: Champion Edition_ on the other hand is not a superset of
  _Street Fighter II_, as in addition to the new playable characters, the
  gameplay has changed due to rebalancing.