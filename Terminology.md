To understand how Retool works, first you need to understand some terminology.

### 1G1R

"One game, one rom." The "rom" bit aside, 1G1R is an ideal that states that
for the many, many different versions of a single title that are available
around the world, you should only really possess one. It then becomes a
question of which one...

### Parent/clone

Dat files can mark titles as being a "parent" or "clone" of one another &mdash;
effectively setting up a relationship between two or more titles.

The concept comes from [MAME](https://www.mamedev.org), and enables one of the
ways in which it organizes its ROMs. The "parent" ROM contains the base or
common files for a game, while "clone" ROMs only contain files that are
different from the parent. If you load a clone game in MAME, it's smart enough
to load the base files from the parent, and any of the modified files it needs
from the clone.

While people have used parent/clone relationships to try to achieve 1G1R status
for collections outside of MAME, realistically the system
[breaks down](/unexpectedpanda/retool/wiki/Usage-and-options#export-in-legacy-parentclone-dat-form)
when you're talking about trying to differentiate large, single-file disc images
instead of a few individual files that are modified from a parent.

In the case of Retool, when we refer to parent, we're using the term to mean the
canonical, 1G1R version of the title you want, whereas all other versions are
considered clones &mdash; and aren't included in the output dat unless you set `-x`
as an option.

### Clone lists

Clone lists are JSON files that manually define relationships between titles
that Retool ordinarily wouldn't automatically pick up. They're useful both for
matching titles of completely different names, and for overriding some of the
default choices that Retool makes.

Clone lists are stored in the `clonelists` subfolder, organized by system name.
Retool selects the correct clone list by checking the `<name>` tag in the
header of the input dat, then looking for a matching filename in the
`clonelists` folder. If a file isn't found, then only Retool's automatic
parent/clone detection is used.

[Learn more about clone lists](clone-lists)

### Normalized disc names

Retool attempts to align all naming variants for discs to the one standard
&mdash; that is, variants like _(Disc 1)_, _(Disc A)_, _(Disco Uno)_, and
_(Side A)_ all become _(Disc 1)_ as far as Retool is concerned, and this
is what is used throughout clone lists. This only affects the short name
and tag free name of a title &mdash; the full name as defined by Redump still
survives in the output dat file.

### Short names

Retool uses the _short name_ of titles to automatically group like titles
together. The short name is what it sounds like &mdash; a stripped down version
of a title's full name that removes things like region tags, language tags,
versions, and normalizes the disc names.

Here's an example of how full names translate to short names.

FULL NAME              | SHORT NAME
-----------------------|----------------------------
Ace Combat 3 - Electrosphere (Japan, Asia) (Disc 1) (Rev 1) | Ace Combat 3 - Electrosphere (Disc 1)
Ace Combat 3 - Electrosphere (Japan) (Disc 1) | Ace Combat 3 - Electrosphere (Disc 1)
Densha de Go! (Japan) (PlayStation the Best)   | Densha de Go!
Dragon Lore II - Il Cuore del Dragone (Italy) (Disco 3) (Rerelease)     | Dragon Lore II - Il Cuore del Dragone (Disc 3)
7th Guest, The (Europe) (Disc 2) (v1.2) (Alt 2) | 7th Guest, The (Disc 2)

Short names also make it easy in clone lists to match titles without
having to specifically name every region and language variant of a title.

To see exactly which tags are stripped, check the `ignore_tags`,
`promote_editions`, and `demote_editions` arrays in `internal-config.json`.

### Tag free names

The tag free name is the full name of a title, with disc names normalized,
and tags stripped from it as defined in the  `ignore_tags`, `promote_editions`,
and `demote_editions` arrays in `internal-config.json`. Unlike short names,
tag free names still include regions and languages.

### Implied languages

An implied language is the dominant known language for a region. For the USA,
it's English. For Brazil, it's Portuguese. Implied languages are used
when a title doesn't have languages listed explicitly in its filename, or
in the Redump database.

Implied languages help Retool to determine the intent of the user when it
comes to selecting parents. For example, say a user has set the following
region order:

1. USA
1. Canada

If the Canadian version of a title is better than the USA version, because
Retool knows these are both predominantly English-speaking nations, it can
choose to ignore the region priority and select the Canadian title instead.
Note that this only applies to titles that are manually set in clone lists
with a priority of `0`.

Implied languages are also used in situations where Retool has to choose
between two titles of the same region, but with different language support.
It will refer to the user's region order, and the related implied language
for each region to see which languages are more important to the user, and
thus which version of the title to keep.

Some regions don't have an implied language. For example, a title from Asia
could be in Chinese, Japanese, English, or otherwise, but because you can never
really tell, an implied language isn't assigned.