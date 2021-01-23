**Using Retool CLI? [Read the CLI version of this document](Custom-filters-(CLI)).**

---

Retool GUI features two tabs that give the user power to include or exclude
titles that Retool ordinarily wouldn't. They are called
**Custom global filters** and **Custom system filters**. As you fill in the
input boxes in those tabs, files are generated in the `user-filters` folder that
record your preferences.

This is a power user feature that requires some reading. For the easiest path
forward, use full matches in your includes and excludes, and read about
[global versus system filters](#global-versus-system-filters).

> If there is a situation where Retool has genuinely missed a relationship
> between titles, please don't just create a filter &mdash;
> [create an issue](https://github.com/unexpectedpanda/retool/issues) too so the
> clone lists or Retool can be updated.

## Includes and excludes

Both the **Custom global filters** and **Custom system filters** tabs have
**Exclude** and **Include** input boxes. How they work is detailed as follows.

### Full matches

For the easiest path forward, you can exclusively use full matches when adding
strings to your excludes and includes. Full matches are prefixed with a pipe
(`|`). For example, if you put the following text in the **Exclude** input box
in the **Custom global filters** tab:

```
|Do You Think it's Hot (USA)
```

And the following text in the **Include** input box:

```
|Do You Think it's Hot (USA) (Alt)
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
If they're not prefixed with `|` or `/`, each line in the **Exclude** and
**Include** input boxes represents a partial match.

For example, if you put the following text in the **Exclude** input box
in the **Custom global filters** tab:

```
Hot
Cold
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

But let's say we added a string to the **Include** input box:

```
Ho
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
/^I.*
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
following text in the **Exclude** input box:

```
It's
```

And the following text in the **Include** input box:

```
/^I.*
```

All titles that begin with `I` would still be included, including those that
start with `It's`, as the regex include matches the partial string exclude.

A regex include will never override a full match exclude.

## Global versus system filters

There are two different types of custom filters: global and system. All of the
excludes and includes you add to the global filter apply to every dat you
process in Retool.

A system filter only applies to a specific dat. You will need to load a dat in
Retool GUI before you can edit its system filters.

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