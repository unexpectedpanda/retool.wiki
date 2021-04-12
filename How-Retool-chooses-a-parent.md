There are multiple stages for determining which title is a parent, and which is
a clone.

First, the input dat is split into regions. Each region is then processed in a
user-specified order, as defined by `user-config.yaml`.

Titles within the same region of the same [short name](/unexpectedpanda/retool/wiki/Terminology#short-names)
are grouped together and compared under the following conditions, in the
following order, to determine a parent:

1. Which is from a modern retro system such as Virtual Console, or a mini
   console.
1. Which has the highest version, if applicable.
1. Which has the highest revision, if applicable.
1. Which has the highest ring code, if applicable.
1. Which supports the most implied languages, as defined by the region order.
1. Which crosses multiple regions. For example, a title that is marked as
   _(USA, Europe)_ will generally outrank one marked as _(USA)_.
1. Which has a newer date code.
1. Which doesn't contain an _Alt_, _OEM_, _[b]_, _Hibaihin_, _Covermount_,
  or _Rerelease_ tag.
1. Which contains an EDC tag.
1. Which contains edition tags that have been identified as
   needing to be promoted by the `internal-config.json` file. For example,
   budget versions of titles are generally considered superior as they often
   contain later versions of a title than the original release.
1. Which contains edition tags that have been identified as needing to be
   demoted by the `internal-config.json` file.

The short names of titles are then compared across regions, with the region
priority from `user-config.yaml` being used to determine which title from which
region should become or remain the parent.

After this, [clone lists](/unexpectedpanda/retool/wiki/Clone-lists) are
referenced to assign clones manually to groups, and parent reselection is done
if necessary based on the priorities assigned in the clone lists.