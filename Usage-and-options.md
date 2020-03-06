Retool is a command line tool. If you have Python (preferred) you use it with
the following syntax:

`python retool.py -i <input dat/folder> <options>`

Or for the binary version:

`retool  -i <input dat/folder> <options>`

**Note:** Some systems have the Python 3.x binary installed separately as
`python3`. You might need to run this instead of `python`.

### Options
* `-o` Set an output folder
* `-a` Remove applications
* `-c` Remove compilations that don't have unique titles
* `-d` Remove demos and coverdiscs
* `-e` Remove educational titles
* `-m` Remove multimedia titles
* `-p` Remove betas and prototypes
* `-s` Promote supersets: make things like Game of the Year editions parents
  of regular editions

#### More options information
There are nuances to each of the options you should be aware of before using
them.

##### Demos
Not only does the `-d` option remove any title with a category of _Demos_ or
_Coverdiscs_, it will remove titles that contain the following:

* _(@barai)_
* _(Demo)_
* _(Sample)_
* _(Taikenban)_
* _Trial Edition_

This is because Redump sometimes misses adding demos to the
_Demos_ category, or adds them to another category that takes priority like
_Bonus Discs_.

##### Compilations
Compilations are discs that include multiple titles that aren't part of the
same game series. For example, the title _Project-X & Ultimate Body Blows_.
Importantly, setting `-c` doesn't treat the following as compilations, and
so doesn't remove them:

* **Collections** &mdash; Collections are different from compilations, in that
  collections tend to include the latest versions of a series of games. For
  example, _Assassin's Creed - Ezio Trilogy_ includes _Assassin's Creed II_,
  _Assassin's Creed - Brotherhood_, _Assassin's Creed - Revelations_, and some
  DLC. If a collection only contains the original release of its games, not the
  expanded editions (for example, _Assassin's Creed - Heritage Collection_
  doesn't include the _Assassin's Creed II - Game of the Year_ DLC), then it is
  demoted to a compilation.
* **Demos** &mdash; Demo compilations aren't removed with `-c`, but will be
  removed if you set `-d`.

Compilations are only removed if they contain no games that are unique in the
current Redump set.

##### Supersets
Supersets include Game of the Year Editions, Special Editions, expansions and
refinements of the original title (for example, _Ninja Gaiden Black_ compared
to _Ninja Gaiden_), 32X versions of Sega CD games, and collections of titles
(refer to [Compilations](#Compilations) to understand the difference between
compilations and collections). They don't include Collectors Editions that were
released simultaneously with the original title &mdash; these are set to
parents as default.

Setting the `-s` option makes the superset title the parent of the original
title. For example,
_Elder Scrolls III, The - Morrowind - Game of the Year Edition_ would become
the parent of _Elder Scrolls III, The - Morrowind_.

Because many supersets have more discs than the original title, setting
up a proper parent/clone relationship often involves assigning the original
title as a clone of disc one of the superset.

###### Superset exclusions

* Fighting games that have received rebalancing are excluded from supersets.
  There's such strong preferences for different versions, it's worth keeping
  them all. This means _Virtua Fighter Remix_ on Saturn is a superset, as it's
  just a bug fixed, visually enhanced version of _Virtua Fighter_.
  _Street Fighter II: Champion Edition_ on the other hand is not a superset of
  _Street Fighter II_, as in addition to the new playable characters, the
  gameplay has changed due to rebalancing.
* It's incredibly Anglo-centric, but if a superset of an English-speaking
  title doesn't exist in a Redump dat yet, the standard English title won't get
  demoted under, say, the German version of the superset title.