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
There is support for multi tenancy (tenant discriminator columns).

## Data Type / OR-Mapper Support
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
* definition of columns to be added to all tables of this category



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

## A Minimal Example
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

Please note that the maximum field length as defined in the DTO (for example for the text1 and text2 fields) corresponds to the table column length used in the CREATE TABLE DDL. Also, the required / optional setting maps to NOT NULL in the DDL.

# A Closer Look on Selected Grammar Elements

## Types of Generated Classes

The simple example generated a straightforward JPA entity class.
Modify the example and define the entity as abstract:

        abstract entity BoxedTypesEntity category tests is BoxedTypes {
            ...
        }

Now a **@MappedSuperclass** instead of an **@Entity** will be generated.

You can also define an **@Embeddable**. For this, the syntax is much simpler, because an embeddable does not need a table category:

        embeddable BoxedTypesEmbeddable is BoxedTypes {}

The DTOs used to define the fields of an embeddable should be declared **final**.

## Mapping of Scalar Field Types

The Java primitives and boxed types are mapped as expected. For integral numbers, the DDLs define either directly corresponding data types if the database supports it (int, bigint for Postgresql) or a general NUMBER data type with an appropriate number of digits (Oracle).

If the database does not support booleans natively, a number will be used, using 0 for false and 1 for true.

If the database does not support UUIDs natively, it will be stored as a binary byte array of length 16.

As mentioned before, the JODA date / time types are mapped as OR mapper specific user types.

JSON data types can be stored natively or as a String / VARCHAR*. You can select how JSON types will be stored, this is discussed further below. 

Enums will be stored as a number (using the ordinal()) or string (storing the token). This depends on if token mappings have been specified for the enum. For Tokenizable enums, for some databases the generator examines the defined tokens and either generates a VARCHAR or an NVARCHAR, depending on the tokens.
XEnums will always be stored as strings, representing the value by the token.

Enumsets will be stored as numbers (bitmap) or strings (using the contained tokens concatenated).


## Mapping of Objects
If the DTO contains another DTO, there are multiple possibilities:
* the object could be stored in serialized form
* the object could be stored in a separate child entity (using a @ManyToOne or @OneToOne relationship)
* the object can be flattened into the main entity (if defined as @Embeddable)

## Lists / Collections
If the DTO contains a List, that list normally is stored in a separate child entity, using a @OneToMany relationship. The persistence DSL allow supports @ElementCollections.

A special feature for lists of scalar data types is unrolling. For this, an upper bound on the list length must be specified in the DTO and the unroll property defined. Then the entity will contain multiple scalar fields, with names suffixed by a 2 digit numeric counter.

A short example outlines the use:

    class UnrolledLoop {
        required Long key;
        required Decimal(14,2) required List<3>     amounts properties unroll;
    }

    entity UnrolledLoopEntity category tests is UnrolledLoop {
        pk (key)
    }

This produces the following code:

    @Column(name="amounts01", precision=14, scale=2)
    BigDecimal amounts01;
    public BigDecimal getAmounts01() {
        return amounts01;
    }
    
    public void setAmounts01(BigDecimal _x) {
        amounts01 = _x;
    }
    @Column(name="amounts02", precision=14, scale=2)
    BigDecimal amounts02;
    public BigDecimal getAmounts02() {
        return amounts02;
    }
    
    public void setAmounts02(BigDecimal _x) {
        amounts02 = _x;
    }
    @Column(name="amounts03", precision=14, scale=2)
    BigDecimal amounts03;
    public BigDecimal getAmounts03() {
        return amounts03;
    }
    
    public void setAmounts03(BigDecimal _x) {
        amounts03 = _x;
    }
    public List<BigDecimal> getAmounts() {
        List<BigDecimal> _a = new ArrayList<BigDecimal>(3);
        if (getAmounts01() != null) _a.add(getAmounts01());
        if (getAmounts02() != null) _a.add(getAmounts02());
        if (getAmounts03() != null) _a.add(getAmounts03());
        return _a;
    }
    public void setAmounts(List<BigDecimal> _a) {
        setAmounts01(null);
        setAmounts02(null);
        setAmounts03(null);
        if (_a == null)
            return;
        if (_a.size() >= 1) setAmounts01(_a.get(0));
        if (_a.size() >= 2) setAmounts02(_a.get(1));
        if (_a.size() >= 3) setAmounts03(_a.get(2));
    }

Please note that the fields created in the DDL will not be defined as NOT NULL, because a zero length list is a valid input in this case.

The generated code differs if the list is defined as constant length, with nullable elements.

        optional Decimal(14,2) required List<3..3>     amounts properties unroll;


## Annotations for Field Level Control (Properties)
As seen above, in the BDDL, most directives are at class / entity level. You can provide additional instructions in the BON file already. Since BON does not know about BDDL syntax elements, these are provided via properties, similar to Java annotations.

The following properties are supported:
* **unroll** - valid of collections of type List. Unrolls the list into scalar fields. (With an argument, the suffix format can be defined, for example unroll="%02x" for a hex suffix.
* **active** - valid on boolean fields. Designates this field as the record's **isActive** column
* **version** - valid on integral fields. Designates this field as the JPA optimistic locking **version** column.
* **currentUser** - valid on string type fields. Generates an SQL default which initializes this field with the database specific technical user (for tracking / auditing columns).
* **currentTimestamp** - valid on timestamp / instant fields. Generates an SQL default which initializes this field with the database specific current system timestamp (for tracking / auditing columns).
* **noupdate** - defines that the field contents cannot be changed after creation
* **serialized** - valid on object reference (or object type) fields. Defines that the object should be stored as in serialized form in Bonaparte format (column type is a CLOB)
* **compact** - (addition to previous property) the field is stored in condensed binary form (binary compact bonaparte format)
* **compact** - (for JSON type fields) defines that the data will be stored in binary serialized form
* **native** - (for JSON type fields) defines that a database native JSON type (if supported by the database) will be used to store the field
* **noJava** - skips the field in the JPA entity class (similar to transient)
* **noDDL** - skips the field in DDL statements
* **findBy** - (on fields with unique constraints) generates a utility method which creates a JPA query for a single result
* **listBy** - generates a utility class which returns a list of matching entities
* **listActiveBy** - generates a utility class which returns a list of matching entities which are active
* **ref** - valid on object reference fields using a surrogate key of type Long: Defines that the Java Long field is generated in the JPA entity class in addition to a possible @ManyToOne child entity (and is then the relevant field for updates).
* **simpleref** - valid on object reference fields using a surrogate key of type Long, valid only with argument: similar to **ref**, but stores the expression given in that reference column.
* **notNull** - forces the DDL to have a NOT NULL constraint, regardless of DTO fields being optional
* **nullWhenZero** - used on enumsets: If the enum set is empty, then NULL will be stored in the database instead of 0. This is useful if the enumset is indexed and the database skips null entries in the index.
* **SQLdefault** - the argument is used as a DDL default value (Warning, this may generate code not valid on all databases) (the argument to property default gives the Java expression for the default which sometimes is no valid SQL). An example is

     Decimal(14,2) amount default "BigDecimal.ZERO" properties SQLdefault="0.0";


## Multitenancy
Systems built for SaaS offerings store data for multiple tenants in the same table. An important aspect is that the tenant discriminator should not be visible to the application and therefore not part of the DTOs.
The persistence DSL allows to add one or multiple columns for tenant separation (or other purposes) to the entity / DDL. This is done by referencing

     tenantClass (DTOClass) 

Should hthe tenant discriminator be for some reason part of the DTO, you can as well reference it as

    tenant (tenantColumnName)

## Cacheing
JPA offers a simple cache control for L2. With the keyword cache  in the entity definition you designate an entity to be cacheable. This is JPA standard.

For Eclipselink, you can as well define cache size and expiry time.

    cache (maxObjects) objects for (time) (timeunit)
    cache 1000 objects for 5 minutes

(This will result in code only valid with Eclipselink dependencies.)


## Primary Keys
The DSL allows different types of primary keys. you can either define some class a primary key (a validity check will ensure that the class is either a superclass of the DTO or a final class containing fields which correspond (in name and type) to fields of the DTO) or explicitly list a number of fields (composite key if more than one field is given).

    pk is (NameOfPrimaryKeyClass)

or

    pk ((comma separated list of fields))


# Appendix: Grammar Reference

## Top Level

[[images/bddl-1.png]]

## Entity Definition

[[images/bddl-2a.png]]

[[images/bddl-2b.png]]

[[images/bddl-2c.png]]

[[images/bddl-2d.png]]

## Relationships

[[images/bddl-3a.png]]

[[images/bddl-3b.png]]





 