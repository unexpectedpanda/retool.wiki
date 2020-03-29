#### How did you figure out what the clones were?

I went through each dat's titles to find obvious clones. I then used
[Wikipedia](https://www.wikipedia.org),
[Moby Games](https://www.mobygames.com),
[Retroplace](https://www.retroplace.com), [GameTDB](https://www.gametdb.com),
[VDGB](https://vgdb.io), [VGM](https://www.video-games-museum.com),
[YouTube](https://www.youtube.com), [Amazon.jp](https://www.amazon.co.jp),
[PlayAsia](https://www.play-asia.com/),
[Sega Retro](https://segaretro.org/), the [PSCX2 Wiki](https://wiki.pcsx2.net)
and good old web searching to turn up information. Occasionally I went through
Redump's site for Japanese, Korean, and Chinese characters for the titles, so I
could do translations and find out the equivalent English titles. At some point
I discovered [FilterQuest](https://github.com/UnluckyForSome/FilterQuest), a
similar tool, and added some missing titles from there.

#### Does this create perfect 1G1R Redump dats?

Unlikely. There are bound to be false positives as a result of bad assumptions,
and titles I've missed. There will also be scenarios where the USA title has
been selected, but the version from another region is superior.

But it will get you a lot closer than the default Redump set.

#### Shouldn't you preference less regions in multi-region titles, or less languages in multi-language titles?

I'm following a philosophy that the superset should be the primary title.
Anything with less content is by definition secondary. This is also why I
added the superset option.

#### How do you preference remasters/remakes?

There are many greys in how you define a remaster, but generally both they and
remakes are considered their own games.

#### What do the warnings about clones and parents not not being found mean?

There are two reasons these warnings could appear. The first is that you've
used one of the options, like `-d` to remove demos, and as a result that
title is no longer found in the dat.

The second is if the version of the Redump dat you're using doesn't match the
one that the clone lists were compiled from. A 1G1R dat file will still be
generated, it just means Redump renamed or removed something, and so a
parent/clone relationship was lost.

The older the clone lists get, the less accurate the 1G1R dat becomes when
generated from the most recent Redump dats. You should be able to fix most
issues by updating the clone lists.

In the ideal world, Redump would take this work as a basis for their own
parent/clone project and work the removal options into a Dat-O-Matic-style
interface, extincting this tool in the process.