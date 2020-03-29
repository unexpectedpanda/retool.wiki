Retool is a command line tool. If you have Python, you use it with the
following syntax:

```
python retool.py -i <input dat/folder> <options>
```

Or for the binary version:

```
retool  -i <input dat/folder> <options>
```

A new file is automatically generated, the original file isn't altered.

## Options

* `-o` Set an output folder
* `-g` All options (-abcdemps)
* `-a` Remove applications
* `-b` Remove coverdiscs
* `-c` Remove compilations that don't have unique titles
* `-d` Remove demos
* `-e` Remove educational titles
* `-m` Remove multimedia titles
* `-p` Remove betas and prototypes
* `-s` Promote supersets: make things like Game of the Year editions parents
  of regular editions

### More options information

There are nuances to each of the options you should be aware of before using
them.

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
_Bonus Discs_.

#### Compilations

When you set the `-c` option, compilations found in the input dat are removed
from the output dat.

There are a lot of grey areas in defining what a compilation is. For the most
part, Retool adheres to the following guidelines:

* Compilations are discs that include multiple titles that aren't part of the
  same game series. For example, _Project-X & Ultimate Body Blows_ is a
  compilation, but _Ico & Shadow of the Colossus Collection, The_, is not.
* If a compilation features a unique game that isn't already in the dat for a
  particular Redump system, the compilation is kept.
* If a disc features full games, demos, and utilities, and all the full
  games are already accounted for in Redump, it's considered a compilation. If
  it only features one full game, it's considered a clone. Content that isn't
  a full game is ignored.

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

#### Supersets

**At this point in time, the supersets option only makes sense if you follow
the Retool region ordering, due to a
[limitation](Known-limitations#supersets-and-custom-region-orders) in how
dat files and dat managers work.**

Supersets include game of the year editions, special editions, expansions and
refinements of the original title (for example, _Ninja Gaiden Black_ compared
to _Ninja Gaiden_), 32X versions of Sega CD games, and collections.

By default, Retool considers supersets to be different games to their
original counterparts. Setting the `-s` option overrides that and makes the
superset title the parent of the original title. For example,
_Elder Scrolls III, The - Morrowind - Game of the Year Edition_ would become
the parent of _Elder Scrolls III, The - Morrowind_.

Because many supersets have more discs than the original title, setting
up a proper parent/clone relationship often involves assigning the original
title as a clone of disc one of the superset.

##### Traps
Not everything marked as an "edition" is a superset.

At a certain point in history, game of the year editions were just patched up
versions of the original title with no extras. Additionally, there are plenty
of "special" or "collector" editions of games where the game itself is
identical to the regular release. In these cases, the "editions" have been set
as the default parent, without the need for the `-s` option.

Also at a certain point in time, there were "special" or "limited" editions
that were actually the demo version of the game.

##### Superset exclusions

* Fighting games that have received rebalancing are excluded from supersets.
  There's such strong preferences for different versions, it's worth keeping
  them all. This means that _Virtua Fighter Remix_ on Saturn is a superset, as
  it's just a bug fixed, visually enhanced version of _Virtua Fighter_.
  _Street Fighter II: Champion Edition_ on the other hand is not a superset of
  _Street Fighter II_, as in addition to the new playable characters, the
  gameplay has changed due to rebalancing.
* It's incredibly Anglo-centric, but if a superset of an English-speaking
  title doesn't exist in a Redump dat yet, the original English title won't get
  demoted under, say, the German version of the superset title. This might
  change if I get to revisit the supersets feature in the future.