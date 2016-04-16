# Feature Overview

## Supported Databases
The following database are supported:
* PostgreSQL
* Oracle
* MS SQL server
* SAP HANA

A recent version is recommended.

## Supported JPA Features
The DSL does not cover the full JPA specification, but a significant subset of it, including:
* entities
* mapped superclasses
* embeddables
* element collections
* inheritance
* relationships (@OneToOne, @OneToMany, @ManyToOne, but not @ManyToMany)
* entity converters (with JPA 2.1)
* entity listeners

## Additional Features
The DSL can generate DDL which includes tablespaces, grants and index definitions (unique as well as non unique indexes).

## Data type / OR-Mapper Support
The DSL supports most data types of the DTO DSL. A support library ([persistence-java](https://github.com/jpaw/persistence-java)) adds user data types where required (for example for serialized objects or immutable binary data (ByteArray class).

The DSL itself does not rely on any specific OR mapper, but the support library has code portions which depend on them, here, EclipseLink and Hibernate are supported. (For mapping of [joda-time](http://www.joda.org/joda-time/) data types, the existing library [jadira-usertype](http://jadira.sourceforge.net/usertype-userguide.html) is used, while for EclipseLink, an own user type is defined).

Certain data types may require very recent version of databases (binary JSON requires Postgresql 9.4 or newer). 


***


# Persistence DSL Grammar Elements

## Key Concepts

Source files have the file extension **bddl** (Bonaparte Data Definition Language). The language is targeted at applications where you share properties across a number of database tables. The DSL adds persistence related features to DTOs, for definition of data types, the base DSL is used.
Properties can be defined for groups of database tables. Some properties are defines at package level, for others which span multiple packages, a new concept is used, the table categories.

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

The following properties can be defined for a table category:
* JPA entity listeners which are shared for all entities
* a pattern to generate a database table name
* the database tablespace
* if the table is accompanied by a history table, tracking changes
* if a plausibility check should be done to ensure a primary key is defined for the entity
* if bean validation annotations should be generated
* any grants to autogenerate for tables of this category



### Packages
Packages are used to define the corresponding Java packages of the generated JPA entity classes.
In addition, you can define the following properties at package level:
* prefixes for tables created within this package
* if methods with mapping code (between DTOs and JPA entity classes) should be generated within the JPA entity class
* a prefix for table names
* if generated entity classes should be Serializable


***

# Simple Examples

Before all features are described in detail, let's look at some simple example (a variety of examples can be found in project [persistence-core-test](https://github.com/jpaw/persistence-java/tree/master/persistence-core-test/src/main/bon) of the support library):

Assume we have defined a simple DTO as follows (**test.bon**):

    package tests1 {
    
        class BoxedTypes {
            required Integer int1;
            optional Unicode(80) text1;
            required Unicode(80) text2;
        }
    }

Then we can use this DTO for an entity definition (**test.bddl**):

    import tests1.*
    
    default
        tablenamepattern "test_(entity)"
        tablespacepattern "system"
        ;

    package persistencetest owner scott prefix test {
        grants rw {
            demorole: SELECT,INSERT,UPDATE,DELETE;
        }

        category tests {
           grants rw
        }

        entity BoxedTypesEntity category tests is BoxedTypes {
            pk (int1)
        }
    }

The file first defines some global rules which define the table name pattern and a database table space. Usually you define this once and then just import the definition in every bddl file.

Then it defines a grant definition of name **rw**. All tables to which this grant rule is assigned to will get SELECT,INSERT,UPDATE,DELETE grants to user or role **demorole**.

The grant rule is referenced in the category definition tests. You have to define at least one category, because every entity must reference a category. Usually all grant definitions and category definitions are also in your global definition file and then imported.

Last but not least, the entity of class name **BoxedTypesEntity** is defined. It references the DTO **BoxedTypes** and defines the field **int1** as its primary key.

In the eclipse editor, context sensitive help allows you to select a valid column.
Primary keys can also consist of multiple fields (composite keys).


