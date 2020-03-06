# Clone lists

As the program progresses regions, clone lists are referenced. These define
manually set parent/clone relationships. The rest of this article deals with
editing these files, which you only need to care about if you're going to add
your own parent/clone relationships.

Clone lists are split into individual systems, with Retool using the
contents of the `<name>` tag in the input dat to identify which
parent/clone relationships to load.

* [Working with _renames.py](#Working-with-_renamespy)
* [Working with _compilations.py](#Working-with-_compilationspy)
* [Working with _supersets.py](#Working-with-_supersetspy)
* [Working with _overrides.py](#Working-with-_overridespy)

## Working with _renames.py
There is a specific format for matching clones with parents in the
`_renames.py` file:

```
'parent_short_name': ['clone_1_short_name', 'clone_2_short_name']
```

The parent short name is on the left, while the clones that match it are on the
right. The short name is a title's full name as defined in Redump, stripped of
the following tags:

* (&lt;Regions&gt;)
* (&lt;Languages&gt;)
* (&lt;Version&gt;)
* (&lt;Revision&gt;)
* (&lt;Date&gt;)
* (OEM)
* (Hibaihin)
* (Rerelease)
* (Covermount)

It's also stripped of the following publisher/distributor tags:

* (Sold Out Extreme)
* (Sold Out Software)
* (Xplosiv)
* (PlayStation the Best)
* (PlayStation 2 the Best)
* (Major Wave)

For example, for the full title `Densha de Go! (Japan) (PlayStation the Best)`,
the short name would be `Densha de Go!`.

The short name makes it easy to group together the titles of the same name
across different regions, languages, and releases, and is mostly how Retool
does its automatic detection of clones behind the scenes. For `_renames.py`
though, it's mainly useful shorthand for not having to list every region that
a clone belongs to, or every language that it supports.

Let's take a look at a working example. To match the parent
`FIFA Soccer 10 (USA)` to its clones, the code in `_renames.py` might look like
this:

```
 'FIFA Soccer 10': ['FIFA 10'],
```

Using `FIFA Soccer 10` as the parent short name, Retool goes through the titles
in the relevant Redump dat in region order. It finds `FIFA Soccer 10 (USA)` as
the first full title that matches the short name, and assigns it as the parent.

Retool then goes through the title list in region order to find the longer
versions of the clone short name `FIFA 10`, and discovers
`FIFA 10 (Europe) (En,Pl,Ru,Cs,Hu)`, `FIFA 10 (Europe) (Fr,De)`,
`FIFA 10 (Europe) (En,Sv,No,Da)`, `FIFA 10 (Europe) (En,Es,It,Nl,Pt)`, and
`FIFA 10 (Europe, Australia)`, all of which become clones of
`FIFA Soccer 10 (USA)`.

You only need to list short names that are different to the parent. Titles
that are identical to the parent in other regions automatically get assigned as
clones.

### Disc order
During the matching process, disc names are normalised. That is, everything
becomes `(Disc 1)`, `(Disc 2)`, `(Disc 3)` and so on, instead of variants such
as `(Disc A)`, `(Disco A)`, `(Disc 01)`, `(Disc I)`, and `(Disco Uno)`. While
this is great to help match titles automatically, it does mean that when you're
setting a clone's short name in `_renames.py`, you will need to manually change
non-standard disc names in the title to the standard (for example, `(Disco 1)`
 to `(Disc 1)`) to get a match.

### Excluding unintended title matches: the _King's Field_ problem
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

#### Step one: excluding unintended matches for clone short names
First, let's look at `King's Field (USA)`. We want
`King's Field II (Japan)` to be assigned to it as a clone, but not
`King's Field II (USA)`. Here's how you do it.

```
'King\'s Field': [
    ['King\'s Field II', 'King\'s Field II (USA)'],
    'King\s Field II (PlayStation the Best)'
    ],
```

You'll notice the first clone short name is in a list, instead of being just a
string. This indicates that there are full titles _not_ to match the short name
against. In this example, we've told Retool not to match `King\'s Field II`
against `King's Field II (USA)`, but it will still happily match with the
needed `King's Field II (Japan)`. You can add as many excluded titles as you
like &mdash; anything after the [0] position is considered an exclusion title.

#### Step two: excluding unintended matches for parent short names
Now we need to rescue `King's Field (Japan)`, so it's not marked as a clone of
`King's Field (USA)`. It's as simple as adding another entry to the list, but
this time with the same short name as the parent.

```
'King\'s Field': [
    ['King's Field', 'King\'s Field (Japan)'],
    ['King\'s Field II', 'King\'s Field II (USA)'],
    'King\s Field II (PlayStation the Best)'
    ],
```

This removes `King's Field (Japan)` from the clone processing altogether, and
adds it back in as a parent after the processing has finished.

At this stage,  if you want to take multiple titles out of clone processing that
have the same short name as the parent, you'll need to make multiple entries, as
per the example below:

```
'Motor Toon Grand Prix': [
    ['Motor Toon Grand Prix', 'Motor Toon Grand Prix (Japan)'],
    ['Motor Toon Grand Prix', 'Motor Toon Grand Prix (Japan) (Rev 1)'],
    'Motor Toon Grand Prix 2',
    'Motor Toon Grand Prix 2 (Disc 1)',
    'Motor Toon Grand Prix 2 (Disc 2) (Taisen Sen\'you Disc)',
    'Motor Toon Grand Prix - USA Edition',
    ],
```

## Working with _compilations.py
The purpose of `_compilations.py` is to list compilations that don't have
unique titles. When using the `-c` option, `_compilations.py` is referenced.

The compilations file is similar to the overrides file, in that you use an
entire title's name, not the short name. You'll notice commented out tiles in
there as well &mdash; these are compilations that still have unique titles
compared to Redump's dat.

## Working with _supersets.py
When you use the `-s` option, `_supersets.py` is referenced. It follows a
similar structure to `_renames.py`.

There's a trap here &mdash; if you add a title as a superset, but the original
has clones associated with it in `_renames.py`, you will also have
to list those clones under the superset in `_supersets.py`.

## Working with _overrides.py
Sometimes all the logic in the world still fails. Whether this is because a
title is named oddly, or doesn't quite follow Redump's intended naming scheme,
the result is the same &mdash; you're going to have to force an override.

The structure is similar to `_renames.py`, except here you always use a title's
full name, not its short name.




