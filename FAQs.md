* [What qualifies as a clone?](#what-qualifies-as-a-clone)
* [Does this create perfect 1G1R dats?](#does-this-create-perfect-1g1r-dats)
* [How do you preference remasters/remakes?](#how-do-you-preference-remastersremakes)
* [Why are there still demos included in my 1G1R dat when there's a full version available?](#why-are-there-still-demos-included-in-my-1g1r-dat-when-theres-a-full-version-available)
* [What do the warnings about clones, overrides, or compilations not being found mean?](#what-do-the-warnings-about-clones-overrides-or-compilations-not-being-found-mean)
* [Why doesn't CLRMAMEPro remove some files that it should?](#why-doesnt-clrmamepro-remove-some-files-that-it-should)
* [When I scan an existing set with CLRMAMEPro and a Retool dat, why do I see a lot of "wrong name" messages that match unrelated titles?](#when-i-scan-an-existing-set-with-clrmamepro-and-a-retool-dat-why-do-i-see-a-lot-of-wrong-name-messages-that-match-unrelated-titles)

### What qualifies as a clone?

* Titles that are identical aside from the title screen or languages available.
* Titles with very minimal differences, such as the several reskinned games
  released on Game Boy depending on what licence was available at the time in
  the country.
* Revisions, rereleases, and preproduction versions of titles.

A game might not qualify as a clone, for example, if it has unique levels or
gameplay attributes that aren't a superset of another title.

Related BIOSes are also not considered clones, as different revisions and
regions might be required for different purposes.


### Does this create perfect 1G1R dats?

Unlikely. There are bound to be false positives as a result of bad assumptions,
and titles I've missed. But it will get you a lot closer than the default sets,
or by using a dat manager's 1G1R mode. If you find a problem, [report it](https://github.com/unexpectedpanda/retool/issues).


### How do you preference remasters/remakes?

While there are many greys here, remasters and remakes are generally considered
their own games.


### Why are there still demos included in my 1G1R dat when there's a full version available?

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


### What do the warnings about clones, overrides, or compilations not being found mean?

Ah, you've turned on verbose mode with `--errors`. These warnings tell you that
titles listed in the relevant clone list can't be found in the input dat file.

There are three reasons these warnings could appear. The first is that you've
used one of the options that excludes certain title types. As a result that
title is no longer found in the dat when Retool checks it against the clone
list, and so it gives a warning.

The second is similar to the first: if you've only included a limited number of
regions or languages, there's a chance you'll see warnings as Retool won't find
the titles associated with the missing regions or languages.

The third reasion is if the version of the dat you're using doesn't match the
one that the clone lists were compiled from. A 1G1R dat file will still be
generated, it just means Redump or No-Intro renamed or removed something, and so
a parent/clone relationship was lost.

The older the clone lists get, the less accurate the 1G1R dat becomes when
generated from the most recent dats. You should be able to fix most issues by
updating the clone lists, or using custom filters.


### Why doesn't CLRMAMEPro remove some files that it should?

I've seen a few reports of an issue where there are sets not present in a
Retool dat, but for some reason CLRMAMEPro keeps the files around after
scanning. If you do a fresh install of CLRMAMEPro in a new folder, then load the
dat, it'll behave as it's meant to.

It's highly unlikely that this is caused by Retool dats &mdash; at this point in
time it looks more like an issue on the CLRMAMEPro side. Still, if you do come
across this, please create an [issue](https://github.com/unexpectedpanda/retool/issues)
and upload the problematic CLRMAMEPro folder (minus the backup folder) somewhere
so I can take a closer look. This will hopefully give me a lead on what steps to
take next.

### When I scan an existing set with CLRMAMEPro and a Retool dat, why do I see a lot of "wrong name" messages that match unrelated titles?

**TLDR:** This isn't Retool making a mistake, or anything going wrong; it's
CLRMAMEPro not giving enough detail about what's happening. If you let
CLRMAMEPro do its thing and say yes to everything, you'll end up with a set
that's fine after it's finished processing.

**The full story:** CLRMAMEPro gives misleading messages when it scans existing
non-1G1R Redump sets with a Retool dat, and finds matching files that were
shared between titles in the original Redump dat. This mainly happens with dats
that contain multitrack discs (cue/bin) like Saturn or Mega CD, where it's
common to find the same file across multiple unrelated titles.

Here's an example to help clarify. Let's assume you have the following things:

* Redump's Saturn dat.
* A Retool version of the Saturn dat with a region order of USA > Europe > Japan.
* A folder with a complete Redump Saturn collection.

You run a scan with CLRMAMEPro using the Retool dat against your existing Saturn
collection, and CLRMAMEPro reports something like this:

> wrong name: Z:\Saturn\Area 51 (Japan).zip [wrong: Z:\Saturn\Area 51 (Japan)] [right: Gungriffon (USA)]

On the surface it looks like CLRMAMEPro is claiming that _Area 51_ is
_Gungriffon_ &mdash; which is not true. So what's going on?

First, let's take a look at _Area 51 (Japan)_ and _Gungriffon (USA)_ in the original
Redump Saturn dat, since those are the titles mentioned by CLRMAMEPro:

<pre>
&lt;game name="Area 51 (Japan)"&gt;
	&lt;category>Games&lt;/category&gt;
	&lt;description>Area 51 (Japan)&lt;/description&gt;
	...
	<strong>&lt;rom name="Area 51 (Japan) (Track 2).bin" size="1413552" crc="5af76f8c" md5="5fedd4a8361a9c6ca005b5d48a38ca68" sha1="db9145b3f24a83bcb28a93889001c778d7ab656a"/&gt;</strong>
&lt;/game&gt;
</pre>

<pre>
&lt;game name="Gungriffon (USA)"&gt;
	&lt;category>Games&lt;/category&gt;
	&lt;description>Gungriffon (USA)&lt;/description&gt;
	...
	<strong>&lt;rom name="Gungriffon (USA) (Track 33).bin" size="1413552" crc="5af76f8c" md5="5fedd4a8361a9c6ca005b5d48a38ca68" sha1="db9145b3f24a83bcb28a93889001c778d7ab656a"/&gt;</strong>
	...
&lt;/game&gt;
</pre>

While these titles are not the same game, they _do_ share a file. Name aside,
`Area 51 (Japan) (Track 2).bin` is the exact same file as
`Gungriffon (USA) (Track 33).bin`, with matching sizes and checksums
(crc/md5/sha1). This is common &mdash; this particular file can also be found in
the following titles:

* _Area 51 (Europe) (En,Fr,De,Es)_
* _Area 51 (USA)_
* _Gun Griffon (Europe)_ (multiple times)
* _House of the Dead, The (Japan) (Demo)_
* _Maximum Force (Europe)_
* _Maximum Force (USA)_

Second, if we look at the Retool dat, we can see that due to the region
priority (USA > Europe > Japan), _Area 51 (Japan)_ has been removed in favor of _Area 51 (USA)_.
_GunGriffon (USA)_, being a USA title, makes it in.

When the Retool dat is used in CLRMAMEPro to scan the existing Saturn folder,
and CLRMAMEPro comes across `Area 51 (Japan).zip`, the process goes something
like this:

1. I've found a file called `Area 51 (Japan).zip`.
1. I've checked the current dat, and a set with the same name doesn't exist.
1. I did find a file inside the zip though that matches a file in the
   _GunGriffon (USA)_ set, which _is_ in the dat.
1. I'm making an educated (but incorrect) guess that this is meant to be
   _GunGriffon (USA)_ because of that matching file. Regardless of whether
   that's true, I want to get that file into the _GunGriffon_ set if it needs
   it, then I'll deal with the remaining files.
1. Let's tell the user I'm being helpful!

> wrong name: Z:\Saturn\Area 51 (Japan).zip [wrong: Z:\Saturn\Area 51 (Japan)] [right: Gungriffon (USA)]

**Ultimately, it doesn't matter that _Area 51 (Japan)_ isn't the same game
as _GunGriffon (USA)_, all that's happening here is that CLRMAMEPro is rescuing
the one file from `Area 51 (Japan).zip` it thinks is useful.**

If you let CLRMAMEPro do its thing and say yes to everything, you'll end up with
a set that's fine after its finished processing. If you're worried about
affecting a current set and are looking for peace of mind, there's a way you can
verify things are working as they're meant to:

1. Point the Retool dat in CLRMAMEPro at a new ROM path that's an empty folder.
2. Set your original folder with the existing Redump set in it as an Add path.
3. Use the rebuilder function to create the 1G1R set in the new folder from the
   existing set (make sure to select **Use Add-Paths**).
4. Scan the new 1G1R set with the original Redump dat to verify that the 1G1R
   titles properly match their Redump counterparts. RomVault does a better job
   than CLRMAMEPro here of visually showing you what sets are complete.