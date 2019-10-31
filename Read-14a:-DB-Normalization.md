All About Database Normalization:

- Database normalization is a process used to organize a database into tables and columns
- By limiting a table to one purpose you reduce the number of duplicate data contained within your database
- There are three main reasons to normalize a database:
   - to minimize duplicate data
   - to minimize or avoid data modification issues
   - to simplify queries
- Duplicated information presents two problems
   - It increases storage and decrease performance.
   - It becomes more difficult to maintain data changes.
- First Normal Form: information is stored in a relational table with each column containing atomic values. There are no repeating groups of columns.
- Second Normal Form: table is in first normal form and all the columns depend on the table’s primary key.
- Third Normal Form: table is in second normal form and all of its columns are not transitively dependent on the primary key
