```
This content is under construction and will be completed soon.
```

Clone lists are JSON files that manually define relationships between titles
that Retool ordinarily wouldn't automatically pick up. They're useful both for
matching titles of completely different names, and for overriding some of the
default choices that Retool makes.

Clone lists are stored in the `clonelists` subfolder, organized by system name.
Retool selects the correct clone list by checking the `<name>` tag in the
header of an input dat, then looking for a matching filename in the
`clonelists` folder. If the matching file isn't found, then only Retool's
automatic parent/clone detection is used.

## Editing and creating clone lists
If you're going to edit or create clone lists, you'll need to understand
JSON, arrays, objects, full names,
[short names](/unexpectedpanda/retool/wiki/Terminology#short-names), and how
Retool interprets the clone lists.

Each clone list JSON file can contain up to five different top-level keys,
depending on the specific needs of the input dat file. Not every JSON
file has or needs every key. The keys are as follows:

* [description](#the-description-object)
* [compilations](#the-compilations-array)
* [overrides](#the-overrides-object)
* [conditonal overrides](#the-overrides-object)
* [renames](#the-renames-object)