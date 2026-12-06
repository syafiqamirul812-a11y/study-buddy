# Study Buddy: Held-out Evaluation Questions

A second test set for the Database subject, used to check that the search settings chosen on `questions.md` (the hybrid weight in particular) are not overfit to those 38 questions.

How this set was made:
- Drafted with Claude's help in a different style from `questions.md` (informal wording, "my table has this problem" scenarios, a cross-chapter question), with topics that are not in the first set.
- The source slides were looked up in the PDFs afterwards and checked.
- The questions were **not** run through the search system before being written, and the system settings stay frozen while this set is evaluated.

Format: question, short reference answer in my own words, and the source slides (file and slide numbers). Several `file slides` entries separated by `;` mean any of them counts as a correct source.

---

### H1
Question: Is there any downside to using a DBMS instead of just keeping data in files or spreadsheets?
Answer: Yes. Costs go up, managing the system is more complex, you have to keep up with current versions, you become dependent on the vendor, and upgrade or replacement cycles are frequent.
Source slides: ch01_database-systems_slides.pdf 30

### H2
Question: How do designers find out the rules of a company before they build the database, and why bother writing them down?
Answer: They get them from company managers, policy makers, department managers, written documentation, and interviews with end users. Writing them down standardizes the company's view of the data, helps users and designers communicate, and helps designers understand the data and processes, set relationship rules and constraints, and build an accurate model.
Source slides: ch02_data-models_slides.pdf 7-8

### H3
Question: Can a primary key ever be empty or repeated in a table?
Answer: No. Every primary key value must be unique and no part of the primary key can be null, so each row has its own identity (entity integrity).
Source slides: ch02b_relational-model_slides.pdf 7; ch02b_relational-model_slides.pdf 11

### H4
Question: I want the average price and the number of products for each vendor in one query. What SQL features do I need?
Answer: Aggregate functions such as AVG and COUNT together with a GROUP BY on the vendor column, so each group of rows is reduced to a single row.
Source slides: ch03_sql-dml_slides.pdf 28-29

### H5
Question: Can I update data through a view that has a GROUP BY in it?
Answer: Generally no. Updatable views cannot use GROUP BY expressions, aggregate functions, or set operators, and most restrictions come from joins or group operators inside the view.
Source slides: ch04_sql-ddl-advanced_slides.pdf 14

### H6
Question: I'm designing a school database where students can enrol in many classes and each class has many students. How do I store that in tables?
Answer: Split the many-to-many relationship into two 1:M relationships with an associative (composite) entity such as ENROLL. Its primary key is built from the primary keys of the student and the class, and it can hold extra attributes.
Source slides: ch05_er-modeling_slides.pdf 25; ch05_er-modeling_slides.pdf 37

### H7
Question: Why would someone invent an ID column instead of using something like an email address as the key?
Answer: A made-up (surrogate) key helps when there is no natural key, or when the natural candidate carries embedded meaning or is too long. The natural candidate should still be protected with a unique index and a not-null constraint.
Source slides: ch06_advanced-data-modeling_slides.pdf 22-23

### H8
Question: My invoice table repeats the customer's name and address on every row. What problem does that cause and how do I fix it?
Answer: Storing the same data in many rows is redundancy, and it causes insertion, update, and deletion anomalies. Normalization evaluates and corrects the table structure, splitting the data into separate tables so each fact is stored once and attributes depend on the key.
Source slides: ch07_normalization_slides.pdf 3-6

### H9
Question: whats the difference between a full backup and a differential backup?
Answer: A full backup copies all database objects in their entirety, while a differential backup copies only the objects modified since the last full backup. A transaction log backup copies only the log operations not already covered by a previous backup.
Source slides: ch08_database-design_slides.pdf 7

### H10
Question: what should a backup and recovery plan include?
Answer: At least periodic data and application backups, proper backup identification, convenient and safe backup storage, physical protection of hardware and software, personal access control to the database software, and insurance coverage for the data. The plans must also be tested and practised often.
Source slides: ch09_administration-security_slides.pdf 16-17

### H11
Question: Two cashiers sell the last item in stock at the same moment and both sales go through. What went wrong, and how can the database prevent it?
Answer: This is a lost update: two concurrent transactions update the same data element and one update is lost. Locking prevents it, because a lock gives one transaction exclusive use of a data item until it finishes. The lock manager assigns the locks, and the scheduler orders the operations so the result stays serializable.
Source slides: ch10_transaction-management_slides.pdf 9-11

### H12
Question: How can I let some users see a table but hide certain columns from them?
Answer: Create a view that exposes only the allowed columns and give those users access to the view instead of the base table. Views are used mainly for security and privacy, and view definition is part of authorization management, alongside user access management, DBMS access control, and usage monitoring.
Source slides: ch04_sql-ddl-advanced_slides.pdf 13; ch04_sql-ddl-advanced_slides.pdf 31; ch09_administration-security_slides.pdf 22