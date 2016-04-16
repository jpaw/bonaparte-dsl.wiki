# Persistence DSL Grammar Elements

## Key Concepts

Source files have the file extension **bddl** (Bonaparte Data Definition Language). The language is targeted at applications where you share properties across a number of database tables.
Properties can be defines for groups of database tables. Some properties are defines at package level, for others which span multiple packages, a new concept is used, the table categories.

### Table Categories
In commercial applications, database tables are often grouped, for example by
* configuration tables
* master data tables
* business transaction data 
* logging tables
* interface tables
* history tables
and so on.
An application architecture could for example define that all configuration tables are equipped with columns to track the timestamp of the last row change, as well as a timestamp when the row was created. Also, all configuration tables should share the same tablespace (on databases which support this concept), or have certain grants to database roles set.
Rather than forcing you to establish code review processes to validate this, the Bonaparte persistence DSL allows you to define this in a central place.





