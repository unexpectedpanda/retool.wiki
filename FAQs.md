#### What qualifies as a clone?

* Titles that are identical aside from the title screen or languages available.
* Titles with very minimal differences, such as the several reskinned games
  released on Game Boy depending on what licence was available at the time in
  the country.
* Revisions, rereleases, and preproduction versions of titles.


#### What doesn't qualify as a clone?
A game might not qualify as a clone, for example, if it has unique levels or
gameplay attributes that aren't a superset of another title.

BIOSes are also not considered clones, as different revisions and regions might
be required for different purposes.


#### Does this create perfect 1G1R dats?

Unlikely. There are bound to be false positives as a result of bad assumptions,
and titles I've missed. But it will get you a lot closer than the default
sets, or by using a dat manager's 1G1R mode. If you find a problem,
[report it](https://github.com/unexpectedpanda/retool/issues).


#### How do you preference remasters/remakes?

While there are many greys here, remasters and remakes are generally
considered their own games.


#### What's the "Use suggested region order for English speakers" about in Retool GUI?

It provides a region order that includes all regions, but with a priority tilted
towards English speakers and 60Hz territories. Some choices might look odd at
first glance, so here's the reasoning:

1. USA tends to be the original version of most titles, always includes English,
   and runs at 60Hz for older consoles.
2. World usually indicates a title that serviced USA, Japan, and Europe, and
   should be 60Hz for older consoles.
3. Canadian titles are in English and 60Hz. IIRC, there's only one Canadian
   title that is French only and doesn't have English included.
4. UK titles are in English and 50Hz.
5. Australian titles are in English and 50Hz.
6. Thailand and Singapore are near the top because all of their titles in the
   Redump database include English.
7. Europe is as far down as it is because there are plenty of non-English
   European games, and it runs at 50Hz.

The order then progresses through Asian regions that are likely to have English
versions, with Japan boosted up here as it's a hugely important region for video
games. It's then followed by regions that predominantly speak these languages:
Spanish, Portuguese, French, German, Italian, and Chinese. The remaining regions
are based on how many titles each has in the Redump database.

If you're looking to have an English only set, in addition to the region order
make sure in the **Languages** tab to move **English** to the
**Filter by these languages** field. If you do this, you might want to move
Japan above UK, just in case you can get a 60Hz English supporting title instead
of a 50Hz one.


#### Why are there still demos included in my 1G1R dat when there's a full version available?

Demos are weird to deal with. Some provide a unique experience compared to the
full game. They also lives entirely outside of the production process. For
example, as part of the parent selection process Retool follows this production
order, going through each level until it finds what it's looking for:

1. The highest available production version.
2. If a production version isn't available, the highest available beta version.
3. If a beta version isn't available, the highest available alpha version.
4. If an alpha version isn't available, the highest available proto version.

You'd be hard pressed to argue that a demo offers a more complete experience
than a beta version. Or that an alpha version is more important than a demo.

As a result, when it comes to demos and Retool, you can choose to include them,
or exclude them entirely.


#### What do the warnings about clones, overrides, or compilations not being found mean?

Ah, you've turned on verbose mode with `--errors`. These warnings tell you that
titles listed in the relevant clone list can't be found in the input dat
file.

There are three reasons these warnings could appear. The first is that you've
used one of the options that excludes certain title types. As a result
that title is no longer found in the dat when Retool checks it against the
clone list, and so it complains. The second is similar: if you've only
included a limited number of regions, there's a chance there'll be some
complaining as Retool won't find the associated titles.

The third reasion is if the version of the dat you're using doesn't
match the one that the clone lists were compiled from. A 1G1R dat file will
still be generated, it just means Redump renamed or removed something, and so a
parent/clone relationship was lost.

The older the clone lists get, the less accurate the 1G1R dat becomes when
generated from the most recent dats. You should be able to fix most issues
by updating the clone lists.