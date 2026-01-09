<html><head></head><body><h2>Lecture Topic: Retrieving Data Using SELECT Queries (Practical)</h2><p>This lecture explains <strong>how to read and retrieve data from a table</strong> using SQL <code inline="">SELECT</code> statements.</p><hr><h2>Step 1: Basic SQL SELECT Syntax</h2><pre><code class="language-sql">SELECT column1, column2, ...
FROM table_name;
</code></pre><ul><li><p><code inline="">SELECT</code> → Specifies which columns to retrieve</p></li><li><p><code inline="">FROM</code> → Specifies the table to read from</p></li></ul><h3>Example: Retrieve All Columns</h3><pre><code class="language-sql">SELECT name, id, location, age
FROM employee_info;
</code></pre><ul><li><p>Retrieves <strong>all data</strong> for the specified columns</p></li><li><p>Output shows all rows with these fields</p></li></ul><hr><h2>Step 2: Retrieve Specific Columns</h2><p>If you only need certain information, specify <strong>only those columns</strong>:</p><pre><code class="language-sql">SELECT name, location
FROM employee_info;
</code></pre><ul><li><p>Retrieves <strong>only name and location</strong> for all employees</p></li><li><p>Useful when you don’t need all columns</p></li></ul><hr><h2>Step 3: Retrieve All Columns Using <code inline="">*</code></h2><ul><li><p>Instead of listing every column, use <code inline="">*</code> to retrieve everything:</p></li></ul><pre><code class="language-sql">SELECT *
FROM employee_info;
</code></pre><ul><li><p><code inline="">*</code> → Represents all columns in the table</p></li><li><p>Common practice when you want <strong>complete table data</strong></p></li></ul><hr><h2>Step 4: Key Points to Remember</h2><ul><li><p><code inline="">DESCRIBE table_name</code> → Shows table <strong>schema</strong> (columns, data types, constraints)</p></li><li><p><code inline="">SELECT ... FROM table_name</code> → Shows <strong>actual data/values</strong> in the table</p></li><li><p>Choose <strong>specific columns</strong> if you only need part of the data</p></li><li><p>Use <code inline="">*</code> to retrieve <strong>all columns</strong> quickly</p></li></ul><hr><h2>Practical Example Output</h2>
name | id | location | age
-- | -- | -- | --
Sam | 1 | New Jersey | 21
Lamb | 2 | New York | 22
Iris | 3 | Florida | 23
Lucy | 4 | Charlotte | 24

<hr><h2>Next Steps</h2><ul><li><p>Learn <strong>filtering data</strong> using <code inline="">WHERE</code> clauses</p></li><li><p>Learn <strong>sorting data</strong> using <code inline="">ORDER BY</code></p></li><li><p>Practice combining <code inline="">SELECT</code> with other SQL commands for database testing</p></li></ul></body></html>