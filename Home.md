# Bonaparte DSL Description

The Bonaparte DSLs are 3 separate grammars, the primary DSL's purpose is to define data transfer objects (DTOs) and supports fast serialization / deserialization. The grammar uses concepts similar to the Java programming language, such as packages, classes and fields.

The Persistence DSL for JPA builds on top of this and adds elements to describe the persistence of DTOs in aa relational database. The DSL creates JPA 2.1 entity classes as well as DDL for several databases (Postgresql, Oracle, MS SQL server and SAP HANA).

The Persistence DSL for noSQL builds on top of the first as well, it creates classes which allow to store objects off heap. The generated code offers transactional CRUD operations on key / value pair data, but as well index lookups. This DSL is experimental.


 