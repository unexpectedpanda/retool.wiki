#### Why not use CLRMAMEPro or Romcenter's 1G1R mode with a parent/clone dat?

Historically if you wanted to create a 1G1R set, you'd use a parent/clone dat in
combination with a dat manager like CLRMAMEPro or Romcenter. After loading the
dat into the dat manager, you'd set your desired regions and region order, and
whether or not to filter by languages (assuming the dat has `<release>` tags
properly set up &mdash; something which is vanishingly rare). You'd then trust
the dat manager to choose the perfect parent title for you from your favorite
region, discarding the clones from other regions.

Here's the thing. The parent/clone dat format was created for
[MAME](https://www.mamedev.org), to enable one of the ways in which it organizes
its ROMs. A "parent" ROM in MAME contains the base or common files for a game,
while "clone" ROMs only contain files that are different from the parent. If you
load a clone game in MAME, it's smart enough to load the base files from the
parent, and any of the modified files it needs from the clone.

Standard 1G1R through a dat manager is effectively a hack on top of this system.
In 1G1R mode a dat manager takes the parent and ignores the clones, in an effort
to only include the "best" or most desired version of a title. While on the
surface this seems reasonable, if you look a little closer you start to see the
cracks.

The primary issue is that dat managers and parent/clone dats don't have a
concept of title priority. For example, what happens when there are two copies
of the same title from the same region, but they have different names? Or
different version numbers? Or were published by different companies at different
times? Which title does the dat manager choose then?

Retool figures this out for you. It even identifies the languages of each title
by using multiple sources &mdash; the implied language spoken in the region the
title is from, languages explicitly listed in the title's filename, and
languages listed on Redump's website, which aren't always included in filenames.

After you set up the GUI or `user-config.yaml` to your liking, Retool's output
is already 1G1R, meaning you don't need to select 1G1R mode, regions, or
languages in your dat manager &mdash; just load the dat and go.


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
[FilterQuest](https://github.com/UnluckyForSome/FilterQuest), a similar tool,
and added some missing titles from there.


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