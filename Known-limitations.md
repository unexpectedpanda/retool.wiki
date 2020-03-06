Be aware of the following limitations when using Retool. These might or
might not be addressed in the future.

### Titles marked with (Rerelease) tags are always clones

At this stage it's unclear which of these are the newest version:

* Title
* Title (v1.1)
* Title (Rerelease)

Is the rerelease of version 1.1? Is it of the original? Is it a newer version
than both? Does it have extra content? Redump doesn't make this clear as it
doesn't version all titles. Sometimes, titles that were originally released
on multiple CDs were later released on DVD, which can only be determined by
ISO size.

As such, rereleases are generally marked as clones.

### Disc ring codes

It's unclear whether disc ring codes represent a different version of a game,
or just a different pressing. For the sake of order, I've assigned ring codes
with the highest name as the parent. For example, `SABS` is higher than `SAAS`,
`3S` is higher than `2S`. For grouped ring codes, `1S, 4S` is treated as higher
than `2S`.

This is done manually for now in `_renames.py`, rather than through an
automated process, as it seems ring codes can be anything.