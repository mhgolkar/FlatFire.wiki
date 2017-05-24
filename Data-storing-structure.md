# Database structure
## Database types
Flat Fire supports unlimited databases in three types:
#### STRUCTURED (SRCT)
This kind of databases can store data in tables with row/column structure.
#### FREE
Free databases can store (free) element(s) with a unique id and you can access each element using it's id anywhere. It's similar to storing an array.
You can get these elements as array using "get_free(ID);"
[ID] --> array([Field_0]=>Value_0,[Field_1]=>Value_1,[Field_2]=>Value_2);
#### MIXED (MIXD) 
Mixed databases can store both free elements and tables.
If you add a table to a free db or a free element to a structured db, flat fire will automatically convert FREE or SRCT to MIXD database. You can also connect to database and use this function : mix_it()

## Database files
Database files are in "Database Directory" which is defined in "config.php" file. Databases Directory is "FFDB/Databases/" by default. These files are database core:
- Databases.dbi // stores databases name (id) and type
- Root.rut // very simple format to store root data
- Security.sec
Any database has its own folder in Databases Directory containing:
- DatabaseX.ctr // free elements and tables count storage.
- (if you have a FREE or MIXD db) DatabaseX.idx // free elements index.
- (if you have a SRCT or MIXD db) DatabaseX.src // tables index // also stores table structure.
and some ".3fe" and/or ".tbl" files which each stores a free element or a table.