# Random collection of design-related notes

## Level-2 API ideas

By Level-2 I mean actual GEDCOM semantics as defined in Chapter 2 (Lineage-Linked Grammar). Level-1 is is Chapter 1 grammar which is just a collection of lines, each line represents a tuple `(level, xref_id, tag, value)`.

API for Level-1 is relatively straightforward - it is just an iteration over lines returning each tuple in turn, it does not assign any semantics to returned tuples. Potentially Level-1 API could include level-to-level navigation of some sort (e.g. level=0 tuple could include iterator for level=1 tuples and so on) but I do not think this is very useful for anything.



