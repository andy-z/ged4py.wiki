# Random collection of design-related notes

## Level-2 API ideas

By Level-2 I mean actual GEDCOM semantics as defined in Chapter 2 (Lineage-Linked Grammar). Level-1 is is Chapter 1 grammar which is just a collection of lines, each line represents a tuple `(level, xref_id, tag, value)`.

API for Level-1 is relatively straightforward - it is just an iteration over lines returning each tuple in turn, it does not assign any semantics to returned tuples. Potentially Level-1 API could include level-to-level navigation of some sort (e.g. level=0 tuple could include iterator for level=1 tuples and so on) but I do not think this is very useful for anything.

Level-2 API should provide primitives that are useful for extracting all GEDCOM records from files and navigating between records. There are various consideration though that should be taking into account when defining API, here are few of them:
1.  GEDCOM files could be potentially (very) large, especially if they contain embedded multimedia records. Even though modern hardware usually has lots of available memory it may be better to avoid reading all records into memory. Clients of `ged4py` could still decide to keep all of that stuff in memory if that suits them.
2. Above probably implies iteration-style API for accessing of level-0 records. It should be OK to keep all subordinate records of that level-0 record in memory to avoid frequent file access when accessing sub-records.
3. Navigation between records (e.g. between `INDI` and `FAM`) should be simple and efficient. This sort of contradicts to point 1 above as the referenced records are not necessarily in memory. Some sort of "paging" mechanism would be needed to support dereferencing of the out-of-memory objects. Additionally a subset of records that are frequently referenced and have relatively small size (e.g. `FAM`) could be kept in memory.
4. Above probably implies some sort of indexing of the records which are not in memory. Could be done for example by doing firs pass over whole file to just indexing positions of level-0 records in the file.
5. Also if file has some very large objects (e.g. multimedia) then reading of those object into memory could be delayed.
