[http://en.wikipedia.org/wiki/Data_normalization](http://en.wikipedia.org/wiki/Data_normalization)

Step 1:  First Normal Form (1NF).  Remove repeating groups and identify the primary keys.  Breaking a single structure up into two or more related structures.

[http://en.wikipedia.org/wiki/First_normal_form](http://en.wikipedia.org/wiki/First_normal_form)

Step 2:  Second Normal Form (2NF).  Data should be in 1NF, then remove partial dependencies.  This primarily applies to structures with a composite key - a primary key made up of two or more attributes.  A structure not in 2NF will have some non-key attributes dependent only on one attribute in the composite key, and other non-key attributes dependent only on a second attribute in the composite key, but none of these non-key attributes are dependent on both composite key attributes.  These situations can create many-to-many relationships within the structure.  Partially dependent attributes or many-to-many relationships should be broken out into separate related structures.

[http://en.wikipedia.org/wiki/Second_normal_form](http://en.wikipedia.org/wiki/Second_normal_form)

Step 3:  Third Normal Forms (3NF).  Data should be in 2NF, then remove transitive dependencies.  These are dependencies that are not related at all to the primary key, but are instead related to other non-key attributes.  Transitive dependencies should be removed to separate related structures.

[http://en.wikipedia.org/wiki/Third_normal_form](http://en.wikipedia.org/wiki/Third_normal_form)

[http://www.dreamincode.net/forums/topic/179103-relational-database-design-normalization/](http://www.dreamincode.net/forums/topic/179103-relational-database-design-normalization/)

### Denormalization
[ http://en.wikipedia.org/wiki/Denormalization]( http://en.wikipedia.org/wiki/Denormalization)

Storing data in 3NF is optimal for transactional activity - adds, updates and deletes.  A structure that adheres to 3NF will have faster disk writes.  However, 3NF can be inefficient for reads or analytical activity.  This is because 3NF breaks up data relationships into several smaller structures, many of which will only have meaning when joined with other structures.  The process of joining data structures to satisfy read queries is both labor intensive for the developer, and processor intensive for the machine, with heavy reliance on low level database processes like indexing the data.  When these complex reads are combined with transactional writes, this becomes a source of contention for database resources, resulting in slower reads and writes.  A solution to this is to separate transactions and analytics into two separate databases, using replication or an ETL job (http://en.wikipedia.org/wiki/Extract,_transform,_load) to synchronize them.  The transactional database handling adds, updates and deletes would be structured in 3NF.  The analytical database servicing read requests would be denormalized, storing data in commonly queried structures built explicitly for fast reads.  One form of the analytical database is the data warehouse.  In this model, data that would be separated out in a 3NF structure could be combined in a single structure to create a fast query.

### Resources
* [Database Normalization: First, Second, and Third Normal Forms](http://www.andrewrollins.com/2009/08/11/database-normalization-first-second-and-third-normal-forms/)
* [http://www.dotnetrocks.com/default.aspx?showNum=913](http://www.dotnetrocks.com/default.aspx?showNum=913)