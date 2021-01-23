**Using Retool GUI? [Read the GUI version of this document](Custom-filters-(GUI)).**

---

The files in the `user-filters` folder determine whether a title in a dat
is to be manually included or excluded, based on text strings stored inside the
files. It is intended to give the user the power to add their own
inclusions/exclusions if they have needs beyond what Retool is producing.

This is a power user feature that requires some reading, and an understanding of
YAML to make full use of. For the easiest path forward, use full matches in your
includes and excludes, and read about
[global versus system filters](#global-versus-system-filters).

> If there is a situation where Retool has genuinely missed a relationship
> between titles, please don't just create a filter &mdash;
> [create an issue](https://github.com/unexpectedpanda/retool/issues) too so the
> clone lists or Retool can be updated.

## Includes and excludes

On its first run, Retool generates a `global.yaml` file in the `user-filters`
folder. This file contains `exclude` and `include` sections. Each string added
to these sections is compared against titles in any dat Retool processes. If
a match is found, Retool either removes or keeps that title, regardless of what
its automatic processes would ordinarily do.

> **Escaping special characters**
>
> When writing filters, if you need to use a backslash (`\`) or double quote
> (`"`), you must escape them with a backslash. For example:
>
> * `\\`
> * `\#`

### Full matches

For the easiest path forward, you can exclusively use full matches when adding
strings to your excludes and includes. Full matches are prefixed with a pipe
(`|`). For example, if `global.yaml` featured the following excludes and
includes:

```
exclude:
- "|Do You Think it's Hot (USA)"

include:
- "|Do You Think it's Hot (USA) (Alt)"
```

And the input dat contained the following titles:

```
Do You Think it's Hot (USA)
Do You Think it's Hot (USA) (Alt)
It's Pretty Cold (Japan)
I Can't Find My Hotel (Europe)
```

Then:

* `Do You Think it's Hot (USA)` would be removed from the output dat.
* `Do You Think it's Hot (USA) (Alt)` would be kept in the output dat.

Usually, without this override, the `(Alt)` title would be removed by Retool in
favor of the original.

### Partial matches
If they're not prefixed with `|` or `/`, each line in the `exclude` and
`include` sections represents a partial match.

For example, if `global.yaml` featured the following excludes:

```
exclude:
- "Hot"
- "Cold"
```

And the input dat contained the following titles:

```
Do You Think it's Hot (USA)
Do You Think it's Hot (USA) (Alt)
It's Pretty Cold (Japan)
I Can't Find My Hotel (Europe)
```

Every title would be removed from the output dat. `'Cold'` would match
`It's Pretty Cold (Japan)`, and `'Hot'` would match every other title, as it's
found in both the word `Hot` and `Hotel`.

But let's say we add some strings to the include list:

```
exclude:
- "Hot"
- "Cold"

include:
- "Ho"
```

Now a few things would happen:

* The include for `Ho` would override the exclude for `Hot`.
* The include for `Ho` would prevent Retool from assigning
  `Do You Think it's Hot (USA) (Alt)` to `Do You Think it's Hot (USA)` as a
  clone, ensuring _both_ titles end up in the output dat.

As you can see, you need to be careful when using partial matches. There are
some exceptions when it comes to overrides:

* A partial match include will never override a full match exclude.
* A partial match include will never override a regular expression exclude.

### Regular expressions

If you're familiar with regular expressions (regexes), you know the power (and
pain) that they can bring. To define an include or exclude as a regex instead of
a partial string, prefix it with a forward slash (`/`):
```
exclude:
- "/^I.*"
```

If the input dat contained the following titles:

```
Do You Think it's Hot (USA)
Do You Think it's Hot (USA) (Alt)
It's Pretty Cold (Japan)
I Can't Find My Hotel (Europe)
```

All titles beginning with `I` would be removed from the output dat.

You need to be careful when using a regex include. If a regex include matches a
partial string exclude, it will override that exclude. For example, with the
following include and exclude:

```
exclude:
- "It's"

include:
- "/^I.*"
```

All titles that begin with `I` would still be included, including those that
start with `It's`, as the regex include matches the partial string exclude.

A regex include will never override a full match exclude.

## Global versus system filters

There are two types of custom filter files: global and system. There is only one
global filter file, `user-filters/global.yaml`. All of the excludes and includes
in `global.yaml` apply to every dat you process in Retool.

A system filter file only applies to a specific dat, and unless you're using
Retool GUI, you'll need to create it yourself.

To do so, open the dat you want to process, then look for the `<name>` tag near
the top. For example:

```
<name>Atari - 2600</name>
```

In the `user-filters` folder, create a YAML file with the same name as the
string between the `<name>` tags. In this case, it would be called
`Atari - 2600.yaml`.

Retool will now automatically reference the file whenever the appropriate dat is
processed. Redump and No-Intro usually keep dat names for a very long time, so
your file should generally remain relevant between updates.

Edit the file you created, then add the exclude and include sections to it,
using `global.yaml` as an example. If the `global.yaml` file doesn't exist yet,
run Retool to generate it.

### Global vs system rules

The following applies when using both global and system filter files:

- System includes can override:
    - System excludes
    - Global excludes

- System excludes can override:
    - Global includes

- Global includes can override:
    - Global includes

There are additional behaviors depending on whether you've used
[full](#full-matches), [partial](#partial-matches), or
[regular expression](#regular-expressions) include/excludes, and
these are detailed in the appropriate sections of this document.