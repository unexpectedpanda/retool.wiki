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
* `-x` Output dat/s in legacy parent/clone format. [Learn more about legacy format](#legacy-format).

* `--exclude <filters>`

  Use with the following single letter filters to exclude these types of titles:

  * `a`       Applications
  * `A`       Audio (might include game soundtracks)
  * `b`       Bad dumps
  * `B`       BIOS and other chips
  * `c`       Coverdiscs (discs attached to the front of magazines)
  * `d`       Demos and samples
  * `D`       Add-ons (expansion packs and additional material)
  * `e`       Educational titles
  * `m`       Manuals
  * `M`       Multimedia titles (might include games)
  * `o`       Bonus discs
  * `p`       Pirate titles
  * `P`       Preproduction titles (alphas, betas, prototypes)
  * `r`       Promotional titles
  * `u`       Unlicensed titles
  * `v`       Video

  [Learn more about exclusions](#exclusions)


### Options deep dive

Some of Retool's options have deeper nuances that are useful to know about.
These include:

* [Ripped titles](#ripped-titles)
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

##### Add-ons

Any title with the category of _Add-Ons_ in the input dat. This usually covers
expansion packs and additional materials for titles.

##### Applications

Any title with the category of _Applications_ in the input dat, or that contains
the following text is excluded from the output dat:

* _(Program)_
* _(Test Program)_
* _Check Program_
* _Sample Program_

##### Audio titles

Any title with the category of _Audio_ in the input dat will be excluded from
the output dat. Some of these titles might be used as soundtracks for games.

##### Bad dumps

Any title containing the text _[b]_ in the input dat is excluded from the output
dat.

##### BIOS and other chips

Any title with the category of _Console_ in the input dat, or that contains the
following text is excluded from the output dat:

* _[BIOS]_
* _(Enhancement Chip)_

##### Bonus discs

Any title with the category of _Bonus Discs_ in the input dat. This usually
covers expansion packs and additional materials for titles. These could be
anything other than the main title content, like patches, manuals, collector
discs, or otherwise.

##### Coverdiscs

Any title with the category of _Coverdisc_ in the input dat is excluded from the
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

##### Educational

Any title with the category of _Educational_ in the input dat is excluded from
the output dat.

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

Any title containing the text _Game Boy Advance Video_ or with the category of
_Video_ in the input dat will be excluded from the output dat.