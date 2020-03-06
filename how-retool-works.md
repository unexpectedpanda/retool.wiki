# How Retool works
There are multiple stages for determining which title is a parent, and which is
a clone.

## By region
First, the input dat is split into regions. Each region is then processed in a
specific order. The order of the first 20 regions is intentional, and weighted
towards the English-speaking world. Because of their dominance in the gaming
industry, this means the USA version of a title is usually considered
canonical.

Other factors taken into account include popularity of the language,
availability of titles in that language, and the region's contribution to the
gaming scene. Eventually, because there are precious few region-unique titles,
it just becomes alphabetical order.

<table>
    <tr>
        <td style="border:none">
            <ol>
                <li>USA</li>
                <li>World</li>
                <li>UK</li>
                <li>Canada</li>
                <li>Australia</li>
                <li>New Zealand</li>
                <li>Singapore</li>
                <li>Ireland</li>
                <li>Europe</li>
                <li>Japan</li>
                <li>Asia</li>
                <li>Scandinavia</li>
                <li>Spain</li>
                <li>Argentina</li>
                <li>Latin America</li>
                <li>Brazil</li>
                <li>Portugal</li>
                <li>France</li>
                <li>Germany</li>
                <li>Austria</li>
                <li>Belgium</li>
                <li>China</li>
                <li>Croatia</li>
            </ol>
        </td>
        <td style="border:none">
            <ol start="24">
                <li>Czech</li>
                <li>Denmark</li>
                <li>Finland</li>
                <li>Greece</li>
                <li>Hungary</li>
                <li>India</li>
                <li>Israel</li>
                <li>Italy</li>
                <li>Korea</li>
                <li>Netherlands</li>
                <li>Norway</li>
                <li>Poland</li>
                <li>Russia</li>
                <li>Slovakia</li>
                <li>South Africa</li>
                <li>Sweden</li>
                <li>Switzerland</li>
                <li>Taiwan</li>
                <li>Thailand</li>
                <li>Turkey</li>
                <li>Ukraine</li>
                <li>United Arab Emirates</li>
                <li>Unknown</li>
            </ol>
        </td>
    </tr>
</table>

As the regions are processed, the first time a title is found it becomes a
parent. Every region that title is found in afterwards becomes a clone of that
parent. So _Halo - Combat Evolved (USA)_ would become a parent of
_Halo - Combat Evolved (Europe)_.

Titles are also deduped if they span multiple regions, preferencing titles with
more regions. For example, out of _Grim Fandango (USA)_ and
_Grim Fandango (USA, Europe)_, the latter is chosen as the parent.

## By language
Titles with the same name from the same region, but with different language
sets are also filtered to find the true parent. Usually, this is a phenomenon
limited to Europe, for example _Asterix (Europe) (En,Fr,De,Nl)_ and
_Asterix (Europe) (En,Fr,Es,It)_.

The rules to choose a parent are complex:

- If one title is in English, but the other isn't, the English version becomes
  the parent.
- If both titles are from Europe, and one has languages listed but English
  isn't one of them, and the other has no languages listed, the title with no
  languages is made parent on the assumption that English is likely available.
- If English is listed for both titles, and one title has more languages,
  the title with more languages becomes the parent.
- If English is listed for both titles, and both titles have the same number
  of languages, check for preferred languages one by one, in the following
  order. The first title to not have a preferred language becomes the clone.

  1. Spanish
  1. Portuguese
  1. French
  1. Japanese
  1. German
  1. Italian
  1. Swedish
  1. Danish
  1. Norwegian
  1. Polish
  1. Greek
  1. Dutch
  1. Finnish
  1. Swiss
  1. Hungarian
  1. Russian

## By version and revision
After a parent title has been selected, and potential language dupes made
clones, there might still be various versions and revisions of that title
within the parent's region. For example, _v1.0_ versus _v2.5_, or _Rev A_
versus _Rev B_. In each instance, the highest version is selected.

Note that release versioning isn't supported, for example, where _v0.100_
is considered larger than _v0.99_, even though mathematically that's not true.
Fortunately, there's not much evidence of that style of versioning being used
across Redump dats.

## By media


## Clone lists
As the program progresses regions, clone lists are referenced. These define
manually set parent/clone relationships. [Learn more about the clone
lists](clone-lists).

### _renames.py
The [`_renames.py`](#Working-with-_renames.py) file is always referenced to
check if a parent title has different names in other regions. For example,
apart from the name, _Dance Dance Revolution Ultramix 3 (USA)_ and
_Dancing Stage Unleashed 3 (Europe)_ are the same title, and so the latter is
marked as a clone of the former.

The `_renames.py` file is used to fulfil other parent criteria selection, too:

* If a title was released on multiple operating systems, the version on the
  newer OS is selected as the parent. For example,
  _7th Guest, The (USA) (Disc 1)_ is a DOS title, so
  _7th Guest, The (USA) (Disc 1) (Windows 95)_ is selected as the parent.
* If a title was rereleased on multiple media formats (for example, CD and
  DVD), then the larger media format is usually selected as the parent, taking
  the available languages into account.

### _compilations.py
If `-c` is set, then `_compilations.py` is referenced for compilation
titles to remove.

### _supersets.py
If `-s` is set, then `_supersets.py` is referenced so original titles can be
matched with their superset titles.