# Study Buddy: Evaluation Questions

Starter test set for the Database subject. Each entry has the question, a short reference answer (in my own words), and the source file(s) the answer should be retrieved from.

How I'll use this: run each question through Study Buddy, then check (1) did it retrieve the right source file, and (2) is the answer consistent with the reference answer. Entries marked **multi-source** need more than one file, so they test retrieval across documents.

Source file names follow the pattern `chNN_topic_slides.pdf`.

---

## Ch 1: Database Systems

### Q1
Question: What is metadata?
Answer: Data about data. It describes data characteristics and relationships, and it is how end-user data is integrated and managed.
Source file: ch01_database-systems_slides.pdf

### Q2
Question: What problems do file systems have compared with a DBMS?
Answer: Data redundancy and anomalies, structural and data dependence, lengthy development and extensive programming, difficulty getting quick answers, complex administration, and weak security with limited data sharing.
Source file: ch01_database-systems_slides.pdf

### Q3
Question: When do insertion, update, and deletion anomalies develop?
Answer: When not all of the required changes to redundant data are made successfully.
Source file: ch01_database-systems_slides.pdf

---

## Ch 2: Data Models

### Q4
Question: Which level of data abstraction is the global view of the whole database, independent of hardware and software?
Answer: The conceptual model. External is the end-user view, internal is specific to a chosen DBMS model (hardware independent), and physical covers storage and access methods.
Source file: ch02_data-models_slides.pdf

### Q5
Question: How does the network model differ from the hierarchical model?
Answer: The hierarchical model is an upside-down tree where each record has one parent. The network model lets a record have more than one parent.
Source file: ch02_data-models_slides.pdf

### Q6
Question: What are the main disadvantages of NoSQL databases?
Answer: They need complex programming, have no relationship support, no transaction integrity support, and only provide an eventually consistent model.
Source file: ch02_data-models_slides.pdf

---

## Ch 2 Part 2: Relational Model

### Q7
Question: What does referential integrity require?
Answer: A foreign key may be null (if it is not part of its table's primary key), but every non-null foreign key value must match an existing primary key value in the related table.
Source file: ch02b_relational-model_slides.pdf

### Q8
Question: What is a candidate key, and how does it differ from a superkey?
Answer: A superkey uniquely identifies each row. A candidate key is a minimal (irreducible) superkey, meaning no smaller subset of its attributes is itself a superkey.
Source file: ch02b_relational-model_slides.pdf

### Q9
Question: Which relational operator returns a subset of rows, and which returns a subset of columns?
Answer: Select (restrict) returns a horizontal subset (rows). Project returns a vertical subset (columns).
Source file: ch02b_relational-model_slides.pdf

---

## Ch 3: SQL (DML and Queries)

### Q10
Question: What is the difference between WHERE and HAVING?
Answer: WHERE filters individual rows before grouping. HAVING filters the groups produced by GROUP BY.
Source file: ch03_sql-dml_slides.pdf

### Q11
Question: What does a NATURAL JOIN do?
Answer: It joins on columns with identical names and compatible data types, returns only rows with matching values, and eliminates duplicate columns. If there are no common columns, it returns the product of the two tables.
Source file: ch03_sql-dml_slides.pdf

### Q12
Question: What is a correlated subquery?
Answer: A subquery whose inner query references a column of the outer query, so it executes once for each row of the outer query. It is often used with EXISTS.
Source file: ch03_sql-dml_slides.pdf

### Q13
Question: What is the difference between UNION and UNION ALL?
Answer: UNION combines the rows of two queries without duplicate rows. UNION ALL keeps the duplicates.
Source file: ch03_sql-dml_slides.pdf

### Q14
Question: Which SQL command group do COMMIT and ROLLBACK belong to?
Answer: Transaction control language (TCL). GRANT and REVOKE belong to data control language (DCL).
Source file: ch03_sql-dml_slides.pdf

---

## Ch 4: SQL (DDL and Advanced SQL)

### Q15
Question: How do you add a CHECK constraint to an existing table?
Answer: Use ALTER TABLE with ADD, for example: ALTER TABLE PART ADD CHECK (PART_PRICE >= 0);
Source file: ch04_sql-ddl-advanced_slides.pdf

### Q16
Question: What is a trigger?
Answer: Procedural SQL code that the RDBMS invokes automatically when a given data manipulation event occurs. It has a timing, an event, a level (statement or row), and an action.
Source file: ch04_sql-ddl-advanced_slides.pdf

### Q17
Question: When do you need an explicit cursor in PL/SQL?
Answer: When a SQL statement may return two or more rows. The cursor holds the rows and is processed one at a time using OPEN, FETCH, and CLOSE.
Source file: ch04_sql-ddl-advanced_slides.pdf

### Q18
Question: What is the difference between static SQL and dynamic SQL in embedded SQL?
Answer: Static SQL uses predefined statements and parameters that do not change while the application runs. Dynamic SQL is generated at run time, is slower and needs more resources, and has inconsistent support across vendors.
Source file: ch04_sql-ddl-advanced_slides.pdf

---

## Ch 5: ER Modeling

### Q19
Question: What does an entity correspond to in the relational environment?
Answer: A table, not a row. A row is called an entity instance or entity occurrence.
Source file: ch05_er-modeling_slides.pdf

### Q20
Question: How is an M:N relationship implemented?
Answer: With a composite (associative or bridge) entity that has a 1:M relationship with each parent entity and contains the primary keys of both parents.
Source file: ch05_er-modeling_slides.pdf

### Q21
Question: What is the difference between a strong (identifying) and a weak (non-identifying) relationship?
Answer: In a strong relationship the related entity's primary key contains a primary key component of the parent. In a weak relationship it does not.
Source file: ch05_er-modeling_slides.pdf

---

## Ch 6: Advanced Data Modeling

### Q22
Question: How should overlapping subtypes be implemented, compared with disjoint subtypes?
Answer: Overlapping subtypes need one discriminator attribute for each subtype. Disjoint subtypes use a single discriminator attribute in the supertype.
Source file: ch06_advanced-data-modeling_slides.pdf

### Q23
Question: What is a fan trap?
Answer: A design trap where one entity is in two 1:M relationships to other entities, producing an association between those entities that the model does not express.
Source file: ch06_advanced-data-modeling_slides.pdf

### Q24
Question: When should you use a surrogate primary key?
Answer: When there is no suitable natural key, when the candidate key has embedded meaning or is too long, or when the key is a composite with several data types.
Source file: ch06_advanced-data-modeling_slides.pdf

---

## Ch 7: Normalization

### Q25
Question: What is required for a table to be in 2NF?
Answer: It must be in 1NF and contain no partial dependencies.
Source file: ch07_normalization_slides.pdf

### Q26
Question: What is a transitive dependency?
Answer: A functional dependence among nonprime attributes, where an attribute depends on another attribute that is not part of the primary key.
Source file: ch07_normalization_slides.pdf

### Q27
Question: When is denormalization justified?
Answer: When processing speed matters more than minimal redundancy, for example to avoid extra joins with redundant, derived, or preaggregated data, or to build a temporary table for a report.
Source file: ch07_normalization_slides.pdf

---

## Ch 8: Database Design

### Q28
Question: What are the six phases of the Database Life Cycle (DBLC)?
Answer: Database initial study, database design, implementation and loading, testing and evaluation, operation, and maintenance and evolution.
Source file: ch08_database-design_slides.pdf

### Q29
Question: What is the difference between top-down and bottom-up database design?
Answer: Top-down starts by identifying data sets (entities) and then defines the elements for each. Bottom-up starts with the data elements and groups them into data sets.
Source file: ch08_database-design_slides.pdf

---

## Ch 9: Administration and Security

### Q30
Question: How does the DA role differ from the DBA role?
Answer: The DA does strategic, long-term planning, sets policies, and is DBMS-independent. The DBA executes plans, focuses on daily operations, is technically oriented, and is DBMS-specific.
Source file: ch09_administration-security_slides.pdf

### Q31
Question: What is the difference between an active and a passive data dictionary?
Answer: An active data dictionary is updated automatically by the DBMS with every database access. A passive one needs a batch process to update.
Source file: ch09_administration-security_slides.pdf

---

## Ch 10: Transaction Management

### Q32
Question: What does atomicity mean, and what are the other ACID-related properties listed for transactions?
Answer: Atomicity means all operations of a transaction must complete, or the whole transaction is aborted. The others are consistency, isolation, and durability, plus serializability for concurrent schedules.
Source file: ch10_transaction-management_slides.pdf

### Q33
Question: What is a lost update, and what are the other two main concurrency problems?
Answer: A lost update happens when two concurrent transactions update the same data element and one update is lost. The other two are uncommitted data and inconsistent retrievals.
Source file: ch10_transaction-management_slides.pdf

### Q34
Question: What does two-phase locking guarantee, and what does it not prevent?
Answer: It guarantees serializability (growing phase then shrinking phase) but does not prevent deadlocks.
Source file: ch10_transaction-management_slides.pdf

### Q35
Question: In the wait/die scheme, what happens when a younger transaction requests a lock held by an older one?
Answer: The younger transaction dies (rolls back) and is rescheduled with the same time stamp. An older requester would wait instead.
Source file: ch10_transaction-management_slides.pdf

---

## Multi-source questions (cross-document retrieval)

### Q36
Question: How does a relational database handle a many-to-many relationship, and how is it shown in an ER diagram?
Answer: It is broken into two 1:M relationships through a composite (bridge) entity holding both parents' primary keys. The ER model treats M:N as valid at the conceptual level, but it is implemented in tables through the composite entity.
Source file: ch02b_relational-model_slides.pdf, ch05_er-modeling_slides.pdf

### Q37
Question: Why is data redundancy a problem, and how does normalization address it?
Answer: Uncontrolled redundancy causes inconsistency, entry errors, integrity problems, and update, insertion, and deletion anomalies. Normalization evaluates and corrects table structures to minimize redundancy and reduce those anomalies.
Source file: ch01_database-systems_slides.pdf, ch07_normalization_slides.pdf

### Q38
Question: Which SQL commands save or undo changes, and how do they relate to the atomicity and durability of a transaction?
Answer: COMMIT saves changes permanently and ROLLBACK restores the previous state. Together they let a transaction complete entirely or be undone (atomicity), and committed changes cannot be undone or lost (durability).
Source file: ch04_sql-ddl-advanced_slides.pdf, ch10_transaction-management_slides.pdf
