# SQL Server 

**SQL Server architecture** : 
* https://www.guru99.com/sql-server-architecture.html

**SQL server tutorial** : 
* https://www.tutorialgateway.org/sql/

* http://www.sqlservertutorial.net/

* https://www.1keydata.com/sql/sql.html

* https://www.c-sharpcorner.com/technologies/sql-server

**Indexes** :
* https://www.mssqltips.com/sqlservertip/1206/understanding-sql-server-indexing/

* https://www.codeproject.com/Articles/837192/B-tree-Indexes

* https://www.sqlpassion.at/archive/2015/06/29/primary-key-vs-clustered-index/

* https://docs.microsoft.com/en-us/sql/relational-databases/indexes/clustered-and-nonclustered-indexes-described?view=sql-server-2017 

* https://www.c-sharpcorner.com/uploadfile/nipuntomar/clustered-index-and-non-clustered-index-in-sql-server/

* https://www.codeproject.com/Articles/190263/Indexes-in-MS-SQL-Server

  1. **Spatial index in SQL Server** : 
     * https://docs.microsoft.com/en-us/sql/relational-databases/spatial/spatial-indexes-overview?view=sql-server-2017

  2. **Unique index in SQL Server** : 
     * https://docs.microsoft.com/en-us/sql/relational-databases/indexes/create-unique-indexes?view=sql-server-2017

  3. **Filtered index in SQL Server** : 
     * https://docs.microsoft.com/en-us/sql/relational-databases/indexes/create-filtered-indexes?view=sql-server-2017

  4. **XML index in SQL Server** : 
     * https://docs.microsoft.com/en-us/sql/relational-databases/xml/xml-indexes-sql-server?view=sql-server-2017

  5. **FullText index in SQL Server** : 
     * https://docs.microsoft.com/en-us/sql/t-sql/statements/create-fulltext-index-transact-sql?view=sql-server-2017

  6. **Indexes with Included Columns in SQL Server** : 
     * https://docs.microsoft.com/en-us/sql/relational-databases/indexes/create-indexes-with-included-columns?view=sql-server-2017

**Covered Indexes** : 
* https://www.sqlconsulting.com/news1107.htm

**Columnstore indexes** : 
* https://docs.microsoft.com/en-us/sql/relational-databases/indexes/columnstore-indexes-overview?view=sql-server-2017

* https://www.c-sharpcorner.com/blogs/columnstore-index-in-sql-server

**SQL training** :
* https://winand.at/

**While loop** :
* https://docs.microsoft.com/en-us/sql/t-sql/language-elements/while-transact-sql

* https://stackoverflow.com/questions/6069024/syntax-of-for-loop-in-sql-server

**Offset** :
* https://technet.microsoft.com/en-us/library/gg699618(v=sql.110).aspx

**Stored Procedure** :
* https://www.codeproject.com/Articles/414272/Stored-Procedures-DO-NOT-increase-performance

* http://www.c-sharpcorner.com/UploadFile/ca2535/insert-update-and-delete-using-stored-procedure-in-sql-ser/

* http://www.c-sharpcorner.com/UploadFile/rohatash/select-insert-update-delete-using-stored-procedure-in-sql/

* https://www.w3resource.com/sql/sql-procedure.php

* https://www.c-sharpcorner.com/UploadFile/0c1bb2/insertselectupdate-delete-records-in-single-stored-proce/

**How can I join on a stored procedure?**
* https://stackoverflow.com/questions/921190/how-can-i-join-on-a-stored-procedure

**Stored Procedure Vs Function** :
* https://www.c-sharpcorner.com/UploadFile/2072a9/store-procedure-vs-function-in-sql-server/

**Stored Procedure With Real Time Scenario In SQL Server** : 
* https://www.c-sharpcorner.com/blogs/store-procedure-with-real-time-scenario-in-sql-server

**Functions** :
* http://www.c-sharpcorner.com/UploadFile/b926a6/function-operation-in-sql-database/

* http://www.c-sharpcorner.com/UploadFile/3194c4/user-defined-functions-in-sql-server/
 
* http://www.c-sharpcorner.com/UploadFile/37db1d/creating-and-managing-user-defined-functions-in-sql-server-2008/

**Functions vs Procedure** : 
* https://stackoverflow.com/questions/1179758/function-vs-stored-procedure-in-sql-server

**Transaction** : 
* http://www.c-sharpcorner.com/UploadFile/84c85b/understanding-transactions-in-sql-server/

**How-to-update-two-or-more-tables** : 
* http://thewebthought.blogspot.com/2011/11/sql-how-to-update-two-or-more-tables-at.html

**Can-we-create-two-tables-with-same-name** : 
* http://www.techbrothersit.com/2015/03/can-we-create-two-tables-with-same-name.html

**SQL server** :
* http://searchsqlserver.techtarget.com/feature/Using-the-ORDER-BY-clause-of-the-SELECT-query-in-SQL

* https://msbiskills.com/2018/01/

**Multiple foreign keys** : 
* https://www.sqlservercentral.com/Forums/Topic1540629-3077-1.aspx

* https://stackoverflow.com/questions/2865662/sql-alter-add-multiple-fks

**Update multiple columns** : 
* http://www.dofactory.com/sql/update

**Update multiple rows** : 
* https://stackoverflow.com/questions/11563869/update-multiple-rows-with-different-values-in-a-single-sql-query

* http://grammarofdev.blogspot.in/2013/11/sql-update-multiple-rows-with-single.html

ex.:
UPDATE `membership_list`
  SET `Country` = CASE `ID`
    WHEN '1' THEN 'Antarctica'
    WHEN '3' THEN 'Canada'
  END
WHERE `ID` IN (1,3);

**Insert multiple rows** : 
* https://stackoverflow.com/questions/2624713/how-do-i-insert-multiple-rows-without-repeating-the-insert-into-dbo-blah-part

**SQL Server Pivot** : 
* https://www.techonthenet.com/sql_server/pivot.php

* https://stackoverflow.com/questions/15931607/convert-rows-to-columns-using-pivot-in-sql-server

* https://docs.microsoft.com/en-us/sql/t-sql/queries/from-using-pivot-and-unpivot?view=sql-server-2017

* http://sqlhints.com/2014/03/18/dynamic-pivot-in-sql-server/

* http://www.sqlrelease.com/dynamic-pivot-query-in-sql-server

* https://www.tutorialgateway.org/pivot-sql/

**Unpivot** : 
* https://www.tutorialgateway.org/unpivot-in-sql/

**Real-world-examples-of-3-table-joins-in-SQL** : 
* https://www.quora.com/What-are-some-real-world-examples-of-3-table-joins-in-SQL

**Pivot and Unpivot** : 
* https://www.c-sharpcorner.com/UploadFile/f0b2ed/pivot-and-unpovit-in-sql-server/

**Use Of PIVOT in SQL Server without aggregate function(Dynamic PIVOT)** : 
* https://www.c-sharpcorner.com/forums/use-of-pivot-in-sql-server-without-aggregate-function

**Cursor** :
* http://www.c-sharpcorner.com/UploadFile/63f5c2/cursor-in-sql-server/

**Window Function** :
* https://www.sqlshack.com/use-window-functions-sql-server/

**Triggers** : 
* https://www.c-sharpcorner.com/UploadFile/63f5c2/triggers-in-sql-server/

* https://www.c-sharpcorner.com/UploadFile/a53f1a/triggers-in-sql-server/

**Sql joins** : 
* https://www.c-sharpcorner.com/UploadFile/ff0d0f/joins-in-sql-server/

**How join two tables using sql without common column** ?
* https://stackoverflow.com/questions/32081224/how-join-two-tables-using-sql-without-common-column

* https://www.codeproject.com/Questions/766095/Join-two-table-without-common-field

**Difference between Inner join and Left join** :
* http://a4academics.com/tutorials/24-sql-tutorial/729-difference-between-inner-join-and-left-join

**SQL server- why select is called DML?** : 
* https://www.c-sharpcorner.com/blogs/why-select-is-called-dml

**Ways Of Finding Foreign Key In SQL Server** : 
* https://www.c-sharpcorner.com/blogs/how-can-i-list-foreign-key-in-sql-server

**SQL server query questions** : 
* https://www.c-sharpcorner.com/article/most-asked-sql-queries-in-interview-questions/

**Why cant i group by 1 when its ok to order by 1** : 
* https://stackoverflow.com/questions/3630949/why-cant-i-group-by-1-when-its-ok-to-order-by-1

* https://stackoverflow.com/questions/7392730/what-does-sql-clause-group-by-1-mean

**Dynamic SQL server** : 
* https://www.codeproject.com/Articles/20815/Building-Dynamic-SQL-In-a-Stored-Procedure

**Split in SQL Server** : 
* https://blog.sqlauthority.com/2018/05/04/sql-server-split-comma-separated-value-string-in-a-column-using-string_split/

**Shortcut key for SQL Server** : 
* https://docs.microsoft.com/en-us/sql/ssms/sql-server-management-studio-keyboard-shortcuts?view=sql-server-2017

**Lag & Lead in SQL Server** : 
* https://blog.sqlauthority.com/2011/11/15/sql-server-introduction-to-lead-and-lag-analytic-functions-introduced-in-

**RDBMS vs No-Sql** : 
* https://www.loginradius.com/engineering/relational-database-management-system-rdbms-vs-nosql/

**RDBMS vs No-Sql vs Columnar DB** : 
* http://www.rosebt.com/blog/row-vs-columnar-vs-nosql-databases
* https://www.dbbest.com/blog/nosql-vs-row-vs-column/

**Pages and Extents in SQL Server** :
* https://docs.microsoft.com/en-us/sql/relational-databases/pages-and-extents-architecture-guide?view=sql-server-2017

**Heaps in SQL Server** :
* https://docs.microsoft.com/en-us/sql/relational-databases/indexes/heaps-tables-without-clustered-indexes?view=sql-server-2017

**Fill factor in SQL Server** : 
* https://www.codeproject.com/Tips/830192/Fill-factor-in-SQL-server

**DMV in SQL Server** :
* https://www.codeproject.com/Articles/16861/Dynamic-Management-Views-DMV-A-SQL-Server-Fea

* https://docs.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-views/system-dynamic-management-views?view=sql-server-2017

**Pages in SQL Server** : 
https://stackoverflow.com/questions/4657648/what-is-a-page-in-sql-server-and-do-i-need-to-worry

**Execution sequence in SQL Server** : 
* https://stackoverflow.com/questions/1130062/what-is-the-execution-sequence-of-group-by-having-and-where-clause-in-sql-serve

* https://docs.microsoft.com/en-us/sql/t-sql/queries/select-transact-sql?view=sql-server-2017#logical-processing-order-of-the-select-statement

**Indexed views** : 
* https://www.codeproject.com/Articles/199058/SQL-Server-Indexed-Views-Speed-Up-Your-Select-Quer

* https://docs.microsoft.com/en-us/sql/relational-databases/views/create-indexed-views?view=sql-server-2017

**Materialized View** : 
* https://docs.microsoft.com/en-us/azure/architecture/patterns/materialized-view

* http://aboutsqlserver.com/2011/03/24/indexed-materialized-views-in-microsoft-sql-server/


**SQL Server Execution Plan** : 
* https://www.c-sharpcorner.com/article/sql-server-execution-plans/

* https://www.red-gate.com/simple-talk/sql/performance/graphical-execution-plans-for-simple-sql-queries/

**Logical joins vs Physical joins** : 
* https://sqlwithmanoj.com/2010/10/06/physical-join-vs-logical-join/

**Joins in SQL Server** : 

1. **Logical joins** :
* https://blogs.msdn.microsoft.com/craigfr/2006/07/19/introduction-to-joins/

2. **Physical joins** : 
    1. **Nested loop join** :
     * https://blogs.msdn.microsoft.com/craigfr/2006/07/26/nested-loops-join/

    2. **Merge join** : 
     * https://blogs.msdn.microsoft.com/craigfr/2006/08/03/merge-join/

    3. **Hash join** : 
     * https://blogs.msdn.microsoft.com/craigfr/2006/08/10/hash-join/

     * https://sqlity.net/en/1490/a-join-a-day-the-hash-join/

**Nested loop,Merge and Hash join** :
* http://www.madeiradata.com/loop-hash-and-merge-join-types/

* http://www.sqlserverblogforum.com/2011/10/merge-join-vs-hash-join-vs-nested-loop-join/

* http://www.sqlrelease.com/nested-loop-merge-and-hash-joins-in-sql-server

**Insert multiple records** : 
* https://blog.sqlauthority.com/2007/06/08/sql-server-insert-multiple-records-using-one-insert-statement-use-of-union-all/

**View in SQL Server** : 
* https://www.c-sharpcorner.com/UploadFile/63f5c2/view-in-sql-server/

* https://www.c-sharpcorner.com/article/concept-of-views-in-sql-server/

**Covering Index** : 
* https://www.c-sharpcorner.com/UploadFile/b075e6/improving-sql-performance-using-covering-indexes/

* https://www.red-gate.com/simple-talk/sql/learn-sql-server/using-covering-indexes-to-improve-query-performance/

**Scenario based Questions and queries** : 
* http://www.sqlscientist.com/2014/03/sql-server-interview-questions.html

* https://www.c-sharpcorner.com/blogs/a-scenario-based-sql-interview-queries-test-modeltraining

**Complex queries** : 
* http://www.bullraider.com/database/sql-tutorial/7-complex-queries-in-sql

* https://www.c-sharpcorner.com/article/50-important-queries-in-sql-server/

**Sql server arithmetic operators** : 
* https://www.tutorialgateway.org/sql-arithmetic-operators/

**Try-Catch** : 
* https://www.tutorialgateway.org/sql-try-catch/

**Row_Number** : 
* https://docs.microsoft.com/en-us/sql/t-sql/functions/row-number-transact-sql?view=sql-server-2017

* https://www.c-sharpcorner.com/UploadFile/b1df45/row-number-function-in-sql-server/

**IIF Function** : 
* https://www.tutorialgateway.org/sql-iif-function/

**Assign variable** : 
* https://docs.microsoft.com/en-us/sql/t-sql/language-elements/select-local-variable-transact-sql?view=sql-server-2017

**CTE [Common Table Expression]** : 
* https://www.tutorialgateway.org/sql-server-cte/

* https://www.c-sharpcorner.com/UploadFile/ff2f08/common-table-expression-cte-in-sql-server/

* https://www.c-sharpcorner.com/UploadFile/b5eb6a/common-table-expression-in-sql-server/

**Difference between CTE and View - SQL** : 
* http://knowitbasic.blogspot.com/2013/10/difference-between-cte-and-view-sql.html

**Online SQL Server** : 
* http://rextester.com/l/sql_server_online_compiler

**Regex in SQL Server** : 
* https://stackoverflow.com/questions/8928378/using-regex-in-sql-server

**Array in SQL Server** : 
* https://www.codeproject.com/Questions/473174/CreateplusArrayplusinplusSqlplusServer

**ACID Properties** : 
* https://www.tutorialgateway.org/acid-properties-in-sql-server/

**Split Function** : 
* https://www.aspsnippets.com/Articles/Split-function-in-SQL-Server-Example-Function-to-Split-Comma-separated-Delimited-string-in-SQL-Server-2005-2008-and-2012.aspx

**SQL Server Tips and Tricks** : 
* https://blog.sqlauthority.com/category/sql-tips-and-tricks/

**Employee Table Structure and Schema** : 
* https://dev.mysql.com/doc/employee/en/sakila-structure.html

* http://www.cems.uwe.ac.uk/~pchatter/resources/html/emp_dept_data+schema.html

**Sample Databases** : 
* https://www3.ntu.edu.sg/home/ehchua/programming/sql/SampleDatabases.html

**How does Google query an index of seemingly billions of web pages in a fraction of a second to produce a search result?** : 
* https://www.quora.com/How-does-Google-query-an-index-of-seemingly-billions-of-web-pages-in-a-fraction-of-a-second-to-produce-a-search-result

**Reverse String** : 
* https://www.tutorialgateway.org/sql-reverse-string/

**Types Keys** : 
* https://www.c-sharpcorner.com/UploadFile/f0b2ed/types-of-keys-in-database/


**Change Data Capture** : 
* https://www.tutorialgateway.org/sql-server-change-data-capture/

**Store multiple values in Variable** : 
* https://stackoverflow.com/questions/17745421/sql-server-store-multiple-values-in-sql-variable

  ex. declare @caroptions table
  (
     car varchar(1000)
   )

  insert into @caroptions values ('BMW')
  insert into @caroptions values ('Toyota')
  insert into @caroptions values ('Nissan')

  select * from @caroptions

  Declare @a varchar(max)

  select @a=stuff(
  (select ','+car from @caroptions
  for xml path('')),1,1,''
  )
  select @a


**Convert rows into comma separated values in a column** : 
* http://www.sqlrelease.com/convert-rows-into-comma-separated-values-in-a-column

**Converting row values in a table to a single concatenated string** : 
*https://www.sqlmatters.com/Articles/Converting%20row%20values%20in%20a%20table%20to%20a%20single%20concatenated%20string.aspx

**How Stuff and 'For Xml Path' work in Sql Server** : 
* https://stackoverflow.com/questions/31211506/how-stuff-and-for-xml-path-work-in-sql-server

* http://www.venkateswarlu.co.in/SQLServer/STUFF_AND_FOR_XML_PATH_for_String_Concatenation.aspx

**Merge** : 
* https://www.tutorialgateway.org/sql-merge-statement/

* https://www.red-gate.com/simple-talk/sql/learn-sql-server/the-merge-statement-in-sql-server-2008/

* https://docs.microsoft.com/en-us/sql/t-sql/statements/merge-transact-sql?view=sql-server-2017

**Khan Academy(SQL Server Tutorial)** : 
* https://www.khanacademy.org/computing/computer-programming/sql

* http://sqlzoo.net/wiki/SQL_Tutorial

**Difference Between Row_Number() Rank() And Dense_Rank()** : 
* https://www.c-sharpcorner.com/UploadFile/85ed7a/difference-between-rownumber-rank-and-denserank-in/

* http://www.madeiradata.com/difference-between-row-number-rank-dense-rank-ntile/

**Ranking Function**:
* https://www.tutorialgateway.org/ranking-functions-in-sql-server/

    1. Rank : 
    * https://www.tutorialgateway.org/sql-rank-function/

    2. Dense_Rank : 
    * https://www.tutorialgateway.org/sql-dense_rank/

    3. NTILE Function : 
    * https://www.tutorialgateway.org/sql-ntile-function/

   4. ROW_NUMBER : 
   * https://www.tutorialgateway.org/sql-row_number/

**Percentile_cont vs Percentile_disc** : 
* http://www.dba-oracle.com/t_percentile_cont_vs_percentile_disc.htm

**SQL queries to manage hierarchical or parent-child relational rows** : 
* https://www.codeproject.com/articles/818694/sql-queries-to-manage-hierarchical-or-parent-child

**Hierarchical Query using a Recursive CTE** : 
* https://blog.sqlauthority.com/2012/04/24/sql-server-introduction-to-hierarchical-query-using-a-recursive-cte-a-primer/

**Create a table structure in SQL without using the create command** : 
* https://stackoverflow.com/questions/30747747/how-to-create-a-table-structure-in-sql-without-using-the-create-command

**Order Of Execution Of An SQL Query** : 
* https://www.designcise.com/web/tutorial/what-is-the-order-of-execution-of-an-sql-query

**sp_who (SQL Server)** : 
* https://docs.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-who-transact-sql?view=sql-server-2017

* https://www.c-sharpcorner.com/UploadFile/93126e/sp_who-stored-procedure-in-sql-server-2012/

* http://sqlserverplanet.com/dba/using-sp_who

**sp_who2 (SQL Server)** : 
* https://www.codeproject.com/Tips/862872/sp-who-to-find-dead-locks-in-SQL-Server

* http://sqlserverplanet.com/dba/using-sp_who2

**SQL Server SPID – What is it?** : 
* http://sqlserverplanet.com/dba/spid-what-is-it

**Troubleshooting SQL Server Slowness** : 
* http://sqlserverplanet.com/troubleshooting/sql-server-slowness

**Blocking Processes (lead blocker)** : 
* http://sqlserverplanet.com/troubleshooting/blocking-processes-lead-blocker

**Differences Among CTE, Derived Table, Temp Table, Sub Query And Temp Variable** : 
* https://www.c-sharpcorner.com/article/difference-among-cte-derived-table-temp-table-sub-query/

**DBCC INPUTBUFFER** : 
* https://docs.microsoft.com/en-us/sql/t-sql/database-console-commands/dbcc-inputbuffer-transact-sql?view=sql-server-2017

**Deadlock(SQL Server)** : 
* https://www.c-sharpcorner.com/UploadFile/rohatash/deadlock-in-sql-server-2012/

**CASE WHEN statement for ORDER BY clause** : 
* https://stackoverflow.com/questions/19486882/case-when-statement-for-order-by-clause

**DDL, DML, DQL, DCL, TCL(SQL Server)** : 
* https://www.c-sharpcorner.com/blogs/ddl-dml-dql-dcl-tcl-in-sql1

**Generate XML Using FOR XML(SQL Server)** : 
* https://www.codeproject.com/Tips/393872/Generate-XML-Using-FOR-XML

**Index Seek vs Index Scan** : 
* https://stackoverflow.com/questions/40486539/index-seek-vs-index-scan-in-sql-server/40486614

* https://stackoverflow.com/questions/1136524/sql-server-plans-difference-between-index-scan-index-seek

**Surrogate Key in SQL Server** : 
* https://www.c-sharpcorner.com/UploadFile/ff2f08/surrogate-key-in-sql-server/

**What is the difference between a primary key and a surrogate key?** : 
* https://stackoverflow.com/questions/36773011/what-is-the-difference-between-a-primary-key-and-a-surrogate-key

**Using the SQL Server MERGE Statement to Process Type 2 Slowly Changing Dimensions** : 
* https://www.mssqltips.com/sqlservertip/2883/using-the-sql-server-merge-statement-to-process-type-2-slowly-changing-dimensions/

**SQL Server Clustered Index Behavior Explained via Execution Plans** : 
* https://www.mssqltips.com/sqlservertip/5650/sql-server-clustered-index-behavior-explained-via-execution-plans/

**Difference Between Union and Union All** : 
* https://www.c-sharpcorner.com/UploadFile/ff2f08/difference-between-union-and-union-all-in-sql-server/

**RAISERROR(SQL Server)** : 
* https://docs.microsoft.com/en-us/sql/t-sql/language-elements/raiserror-transact-sql?view=sql-server-2017

* https://www.codeproject.com/Articles/38991/A-Closer-Look-Inside-RAISERROR-SQLServer-2005

**STRING_ESCAPE** : 
* https://docs.microsoft.com/en-us/sql/t-sql/functions/string-escape-transact-sql?view=sql-server-2017

**Choose function** : 
* https://docs.microsoft.com/en-us/sql/t-sql/functions/logical-functions-choose-transact-sql?view=sql-server-2017

**SQL Server Scenarios** : 
* http://www.techbrothersit.com/search/label/SQL%20Server%202016

* https://www.tutorialgateway.org/sql-choose-function/

* https://www.c-sharpcorner.com/blogs/a-scenario-based-sql-interview-queries-test-modeltraining

**Rapidly changing dimension[RDC]** : 
* https://dwbi.org/data-modelling/dimensional-model/20-implementing-rapidly-changing-dimension

**EMP and DEPT table script** : 
* https://arjunjune.wordpress.com/2013/01/15/emp-and-dept-table-script-sql-server/

* https://www.encodedna.com/2012/12/create-dummy-database-tables.htm

**Customer table script** : 
* https://www.w3resource.com/sql/sql-table.php

**Data Types(SQL Server)** : 
* https://www.connectionstrings.com/sql-server-data-types-reference/

**CAST() vs TRY_CAST in SQL Server** : 
* https://database.guide/cast-vs-try_cast-in-sql-server-whats-the-difference/

**CONVERT() vs TRY_CONVERT in SQL Server** : 
* https://database.guide/convert-vs-try_convert-in-sql-server-whats-the-difference/

**45 Essential SQL Interview Questions(SQL Server)** : 
* https://www.toptal.com/sql/interview-questions

**Database Schemas(SQL Server)** : 
* https://www.quackit.com/sql_server/sql_server_2008/tutorial/sql_server_database_schemas.cfm

**What is the importance of schema in sql server?**
* https://stackoverflow.com/questions/2221929/what-is-the-importance-of-schema-in-sql-server	

**SQL Server Index Architecture and Design Guide** : 
* https://docs.microsoft.com/en-us/sql/relational-databases/sql-server-index-design-guide?view=sql-server-2017

**The Search Tree (B-Tree) Makes the Index Fast** : 
* https://use-the-index-luke.com/sql/anatomy/the-tree

**AdventureWorks - tables information(SQL Server)** : 
* http://elsasoft.com/samples/sqlserver_adventureworks/SqlServer.SPRING.KATMAI.AdventureWorks/allTables.htm

**Adventureworks Sample Database(BI/SQL Server)** : 
* http://www.wilsonmar.com/sql_adventureworks.htm

**Merge Replication(SQL Server/BI)** : 
* https://docs.microsoft.com/en-us/sql/relational-databases/replication/merge/merge-replication?view=sql-server-2017

**NEWID(SQL Server)** : 
* https://docs.microsoft.com/en-us/sql/t-sql/functions/newid-transact-sql?view=sql-server-2017

**Differences Among CTE, Derived Table, Temp Table, Sub Query And Temp Variable** : 
* https://www.c-sharpcorner.com/article/difference-among-cte-derived-table-temp-table-sub-query/

**Generate dataset for sql server** : 
* https://mockaroo.com/

* http://generatedata.com/

**Surrogate Key vs Natural Key Differences and When to Use in SQL Server** : 
* https://www.mssqltips.com/sqlservertip/5431/surrogate-key-vs-natural-key-differences-and-when-to-use-in-sql-server/

**Using DATEADD, DATEDIFF and DATEPART T-SQL Functions in Simple Terms** : 
* https://codingsight.com/using-dateadd-datediff-and-datepart-t-sql-functions-in-simple-terms/

**How can I select the first day of a month in SQL** : 
* https://stackoverflow.com/questions/1520789/how-can-i-select-the-first-day-of-a-month-in-sql

**SQL SERVER – Query to Find First and Last Day of Current Month – Date Function** : 
* https://blog.sqlauthority.com/2007/05/13/sql-server-query-to-find-first-and-last-day-of-current-month/

**SQL Query to find the last day of the month** : 
* https://stackoverflow.com/questions/16646585/sql-query-to-find-the-last-day-of-the-month

**Calculate fiscal year in sql select statement?** 
* https://stackoverflow.com/questions/20554611/calculate-fiscal-year-in-sql-select-statement

**What is the difference between the IN operator and = operator in SQL?** 
* https://stackoverflow.com/questions/15182746/what-is-the-difference-between-the-in-operator-and-operator-in-sql

**Identify performance bottlenecks in SQL Server** : 
* https://searchsqlserver.techtarget.com/tutorial/Identify-performance-bottlenecks-in-SQL-Server

**What is a SQL Server deadlock?(SQL Server)** : 
* https://www.sqlshack.com/what-is-a-sql-server-deadlock/

**What is blocking and how does it happen?(SQL Server)** : 
* https://dba.stackexchange.com/questions/4760/what-is-blocking-and-how-does-it-happen

**Understanding a SQL Server execution plan(SQL Server)** : 
* https://developer.rackspace.com/blog/understanding-a-sql-server-execution-plan/

**OPENQUERY (Transact-SQL)** : 
* https://docs.microsoft.com/en-us/sql/t-sql/functions/openquery-transact-sql?view=sql-server-2017

* https://sqlserverplanet.com/tsql/using-openquery

**Schema Binding** : 
* https://www.c-sharpcorner.com/UploadFile/manas1/schemabinding-in-sql-server/

**Spool Operators** : 
* https://www.red-gate.com/simple-talk/sql/learn-sql-server/operator-of-the-week---spools,-eager-spool/
