#### How did you figure out what the clones were?

I brute forced through each dat's titles to find clones. I looked up titles
on [Wikipedia](https://www.wikipedia.org),
[Moby Games](https://www.mobygames.com),
[Retroplace](https://www.retroplace.com), [GameTDB](https://www.gametdb.com),
[VDGB](https://vgdb.io), [VGM](https://www.video-games-museum.com),
[YouTube](https://www.youtube.com), [Amazon.jp](https://www.amazon.co.jp),
[PlayAsia](https://www.play-asia.com/),
[Sega Retro](https://segaretro.org/), the [PSCX2 Wiki](https://wiki.pcsx2.net),
[PlayStation DataCenter](https://psxdatacenter.com/),
[The Cutting Room Floor](https://tcrf.net),
[Atari Mania](http://www.atarimania.com), checked out the Parent/Clone
dats for No-Intro, and did some good old web searching in order to turn up
information. Occasionally I went through Redump's site for Japanese, Korean,
Russian, and Chinese characters for the titles, so I could do translations and
find out the equivalent titles. At some point I discovered
[FilterQuest](https://github.com/UnluckyForSome/FilterQuest), a similar tool, and
added some missing titles from there.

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
sets. If you find a problem,
[report it](https://github.com/unexpectedpanda/retool/issues).

#### How do you preference remasters/remakes?

While there are many greys here, remasters and remakes are generally
considered their own games.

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