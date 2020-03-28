Be aware of the following limitations when using Retool. These might or
might not be addressed in the future.

## Titles marked with rerelease tags are (almost) always clones

At this stage it's unclear which of these are the newest version:

* Title
* Title (v1.1)
* Title (Rerelease)

Is the rerelease of version 1.1? Is it of the original? Is it a newer version
than both? Does it have extra content? Redump doesn't make this clear as it
doesn't version all titles.

As such, rereleases are generally marked as clones, unless it is clearly a DVD
release that supersedes an earlier CD release.

## Disc ring codes

It's unclear whether disc ring codes represent a different version of a game,
or just a different pressing. For the sake of order, I've assigned ring codes
with the highest name as the parent. For example, `SABS` is higher than `SAAS`,
`3S` is higher than `2S`. For grouped ring codes, `1S, 4S` is treated as higher
than `2S`.

Parents and clones with ring codes are assigned manually for now in clone
lists, as it seems ring codes can be anything, making automation difficult.

## Supersets and custom region orders

For now, supersets work best if you follow the same
region order in your dat manager as [Retool does](How-Retool-works#by-region).
Unexpected titles might be selected as the parent if you don't.

This is due to a limitation in the way dat managers currently work, and the
way dat files themselves are formatted. It's possible to work around, but will
require a considerable time investment. The solution basically involves letting
a user select their region and language priority from within Retool. Priority
rankings would be assigned to clones, and Retool would output a stripped-down
dat that features only the 1G1R setup the user wants, with no parent/clone
data at all.

As a side benefit, dat managers that don't understand parent/clone
relationships would then understand the 1G1R dats Retool outputs.