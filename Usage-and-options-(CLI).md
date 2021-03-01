**Using Retool GUI? [Read the GUI version of this document](Usage-and-options-(GUI)).**

---

Retool uses the following syntax:

```shell
python retool.py <input dat/folder> <options>
```

On systems that have both Python 2 and 3 installed, you might need to run
`python3` instead of `python`.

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

Finally, you will find the `prefix` and `suffix` sections. These are for
defining optional prefixes and suffixes to add to each line if you've used the
`--list` option.


## Options

* `--output <output folder>` Set an output folder to save the created dat in.
* `--log` Outputs a pair of text files that lists the titles Retool has kept,
  removed, and identified as a clone in the input dat file. These are organized
  by type.
* `--list` Outputs a text files with each 1G1R title name on its own line. You
  can optionally define a prefix and suffix to add to each line in
  `user-config.yaml`. If the prefix starts with http://, https://, or ftp://,
  each line will be URL encoded.

* `--errors` If a clone or parent isn't found in the current clone list and
  this option is used, Retool reports the problem during processing. Useful for
  tracking down issues when Redump or No-Intro updates their dat files.
* `--nofilters` Don't load custom global and system filters from the user-defined
  folder. [Learn more about custom filters](Custom-filters-(CLI)).

* `-l` Filter by languages using a list (see `user-config.yaml`).
* `-z` Titles ripped from modern platform rereleases, such as those found in
       Virtual Console, replace standard editions (ripped titles might not work
       in emulators). [Learn more about ripped titles](#ripped-titles).
* `-s` Supersets (special editions, game of the year editions, and collections)
       replace standard editions. [Learn more about supersets](#supersets).
* `-x` Output dat/s in legacy parent/clone format. [Learn more about legacy format](#legacy-format).

* `--exclude <filters>`

  Use with the following single letter filters to exclude these types of titles:

  * `a`       Applications
  * `A`       Audio (these might include game soundtracks)
  * `b`       Bad dumps
  * `B`       BIOS and other chips
  * `c`       Compilations with no unique titles
  * `C`       Coverdiscs (discs attached to the front of magazines)
  * `d`       Demos and samples
  * `e`       Educational titles
  * `m`       Manuals
  * `M`       Multimedia titles (these might include games)
  * `p`       Pirate titles
  * `P`       Preproduction titles (alphas, betas, prototypes)
  * `r`       Promotional titles
  * `u`       Unlicensed titles
  * `v`       Video
    \
    [Learn more about exclusions](#exclusions)


### Options deep dive

Some of Retool's options have deeper nuances that are useful to know about.
These include:

* [Ripped titles](#ripped-titles)
* [Supersets](#supersets)
* [Legacy format](#legacy-format)
* [Exclusions](#exclusions)

#### Ripped titles

No-Intro pairs titles from platforms like Steam or Virtual Console with the
original platform they were intended for. So for example, Switch Virtual Console
titles that came from the SNES have their ROMs ripped, and added to the SNES
dat.

By default, Retool demotes these titles as they tend not to play well on
emulators. Setting this option promotes these titles instead, making them the
1G1R version.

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

#### Legacy format

When you set the `-x` option, Retool exports a dat with parent/clone
relationships intact. You shouldn't use this dat with dat managers. It's
purely for use with Clonerel, and for analyzing how title relationships change
as Redump and No-Intro update their databases via diffing in an IDE. Basically,
unless you're updating clone lists, leave this option alone, and just use
Retool's standard output.

#### Exclusions

You exclude specific types of titles with the `--exclude` option, followed by
the exclusion filter. For example, to exclude applications, audio titles, and
demos, you would type:

```
retool.py <input dat> --exclude aAd
```

Here's what each exclusion filter specifically does.

##### Applications

Any title with the category of _Applications_ in the input dat, or that contains
the following text is excluded from the output dat:

* _(Program)_
* _(Test Program)_
* _Check Program_
* _Sample Program_

##### Audio titles

Any title with a category of _Audio_ in the input dat will be excluded from the
output dat. Some of these titles might be used as soundtracks for games.

##### Bad dumps

Any title containing the text _[b]_ in the input dat is excluded from the output
dat.

##### BIOS and other chips

Any title with the category of _Console_ in the input dat, or that contains the
following text is excluded from the output dat:

* _[BIOS]_
* _(Enhancement Chip)_

##### Compilations

Compilations found in the input dat are excluded from the output dat.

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

##### Coverdiscs

Any title with a category of _Coverdisc_ in the input dat is excluded from the
output dat.

##### Demos and samples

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

##### Manuals

Any title containing the text _(Manual)_ is excluded from the output dat.

##### Multimedia titles

Any title with a category of _Multimedia_ in the input dat is excluded from the
output dat. These titles might include games.

##### Pirate titles

Any title containing the text _(Pirate)_ is excluded from the output dat.

##### Preproduction titles

Any title with the category of _Preproduction_ in the input dat, or that
contains the following text is excluded from the output dat:

* _(Alpha [0-99])_
* _(Beta [0-99])_
* _(Pre-production)_
* _(Proto [0-99])_
* _(Review Code)_

##### Promotional titles

Titles that contain the following text in the input dat are excluded from the
output dat:

* _(Promo)_
* _EPK_
* _Press Kit_

##### Unlicensed titles

Any title containing the text _(Unl)_ is excluded from the output dat.

##### Video titles

Any title with a category of _Video_ in the input dat will be excluded from the
output dat.