<html><head></head><body><h1>Creating Tables in SQL</h1><h2>Why Do We Create Tables?</h2><ul><li><p>Tables are used to <strong>store data in row and column format</strong>.</p></li><li><p>Each table represents a <strong>real-world entity</strong> (example: company, employee, student).</p></li><li><p>Data inside a table is:</p><ul><li><p>Structured</p></li><li><p>Easy to search</p></li><li><p>Easy to manage</p></li></ul></li></ul><hr><h2>CREATE TABLE Statement</h2><ul><li><p>To create a table in a database, we use the <strong>CREATE TABLE</strong> keyword.</p></li><li><p>This command tells the database system to create a <strong>new table</strong>.</p></li></ul><h3>Basic Syntax</h3><pre><code class="language-sql">CREATE TABLE table_name (
    column1 datatype,
    column2 datatype,
    column3 datatype,
    ...
);
</code></pre><hr><h2>Important Points About Table Creation</h2><ul><li><p>A table can have <strong>multiple columns</strong>.</p></li><li><p>Each column must have a <strong>data type</strong>.</p></li><li><p>A table can have <strong>only one PRIMARY KEY</strong>.</p></li><li><p>PRIMARY KEY can be:</p><ul><li><p>One column</p></li><li><p>Or a combination of multiple columns</p></li></ul></li></ul><hr><h2>Example: Creating a Company Table</h2><h3>Requirement</h3><p>We want to create a table to store company employee details such as:</p><ul><li><p>ID</p></li><li><p>Name</p></li><li><p>Address</p></li><li><p>Salary</p></li><li><p>Join Date</p></li></ul><h3>SQL Query</h3><pre><code class="language-sql">CREATE TABLE company (
    id INTEGER PRIMARY KEY NOT NULL,
    name TEXT NOT NULL,
    address CHAR(50),
    salary REAL,
    join_date DATE
);
</code></pre><hr><h2>Understanding Each Column</h2>
Column Name | Data Type | Description
-- | -- | --
id | INTEGER | Unique employee ID
name | TEXT | Employee name
address | CHAR(50) | Employee address (max 50 chars)
salary | REAL | Employee salary
join_date | DATE | Employee joining date

<hr><h2>What Happens After Running CREATE TABLE?</h2><ul><li><p>If the query is correct:</p><ul><li><p>Table is created successfully</p></li><li><p>Message like <strong>"Query executed successfully"</strong> appears</p></li></ul></li><li><p>If there is an error:</p><ul><li><p>Database shows an <strong>error message</strong></p></li></ul></li></ul><hr><h2>Verifying Table Creation in PostgreSQL</h2><ul><li><p>Refresh the database schema</p></li><li><p>Newly created table appears under <strong>Tables</strong></p></li><li><p>Click on the table to view:</p><ul><li><p>Columns</p></li><li><p>Data types</p></li><li><p>Constraints</p></li></ul></li></ul><hr><h2>Table Structure View</h2><ul><li><p>Data is displayed in <strong>row and column format</strong></p></li><li><p>Currently:</p><ul><li><p>Columns are present</p></li><li><p>No records (rows) exist</p></li></ul></li></ul><hr><h2>Important Note</h2><ul><li><p>Table is created successfully</p></li><li><p>No data is inserted yet</p></li><li><p>Data insertion will be covered in the <strong>next session</strong></p></li><li><p>Next topic will also include:</p><ul><li><p>PRIMARY KEY</p></li><li><p>FOREIGN KEY (in detail)</p></li></ul></li></ul><hr><p>✅ Table creation is complete and verified successfully.</p></body></html>