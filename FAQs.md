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