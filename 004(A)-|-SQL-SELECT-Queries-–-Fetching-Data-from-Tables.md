<html><head></head><body><h1>SQL SELECT Queries – Fetching Data from Tables</h1><h2>Lecture Title</h2><p><strong>Using SELECT and DISTINCT to Retrieve Data</strong></p><hr><h2>1. Starting SQL Queries</h2><p>Till now, we learned how to:</p><ul><li><p>Create tables</p></li><li><p>Insert data</p></li><li><p>Update records</p></li><li><p>Delete records</p></li><li><p>Modify table structure</p></li></ul><p>Now, we focus on <strong>retrieving data</strong> from tables using <strong>SQL queries</strong>.</p><hr><h2>2. Selecting the Database</h2><p>Before running queries, you must point to the required database.</p><pre><code class="language-sql">USE data;
</code></pre><p>✔ Database is now selected</p><hr><h2>3. Checking Available Tables</h2><p>To see how many tables exist in the database:</p><pre><code class="language-sql">SHOW TABLES;
</code></pre><p>Example output:</p><ul><li><p><code inline="">employee_info</code></p></li></ul><hr><h2>4. SELECT Statement (Basic Query)</h2><h3>Purpose</h3><ul><li><p><code inline="">SELECT</code> is used to <strong>fetch data from table columns</strong></p></li></ul><h3>Syntax</h3><pre><code class="language-sql">SELECT column_name FROM table_name;
</code></pre><hr><h3>Example 1: Select a Single Column</h3><pre><code class="language-sql">SELECT age FROM employee_info;
</code></pre><p>✔ Displays only the <code inline="">age</code> column</p><hr><h3>Example 2: Select Multiple Columns</h3><pre><code class="language-sql">SELECT age, gender FROM employee_info;
</code></pre><p>✔ Displays both <code inline="">age</code> and <code inline="">gender</code> columns</p><hr><h3>Example 3: Select All Columns</h3><pre><code class="language-sql">SELECT * FROM employee_info;
</code></pre><p>✔ Displays <strong>all columns</strong> from the table</p><hr><h2>5. Selecting Duplicate Data</h2><p>Assume the table contains duplicate employee names:</p>
name | age | gender
-- | -- | --
Sam | 25 | M
Ram | 30 | M
Sam | 28 | M
Ram | 35 | M

<hr><h2>8. Real-Time Use Case</h2><ul><li><p>An employee may work in <strong>multiple roles or branches</strong></p></li><li><p>Their name may appear multiple times</p></li><li><p>To count <strong>unique employees</strong>, we use <code inline="">DISTINCT</code></p></li></ul><p>Example:</p><pre><code class="language-sql">SELECT DISTINCT name FROM employee_info;
</code></pre><hr><h2>9. Assignment (Practice)</h2><ol><li><p>Insert <strong>4 more rows</strong> with duplicate employee names</p></li><li><p>Run:</p></li></ol><pre><code class="language-sql">SELECT name FROM employee_info;
</code></pre><ol start="3"><li><p>Run:</p></li></ol><pre><code class="language-sql">SELECT DISTINCT name FROM employee_info;
</code></pre><ol start="4"><li><p>Observe the difference and understand why <code inline="">DISTINCT</code> is important</p></li></ol><hr><h2>10. Key Takeaways</h2><ul><li><p><code inline="">SELECT</code> → fetches data from tables</p></li><li><p><code inline="">*</code> → selects all columns</p></li><li><p><code inline="">DISTINCT</code> → removes duplicate values</p></li><li><p>Common interview question</p></li></ul><hr><p>➡️ Next: <strong>Filtering data using WHERE clause</strong></p></body></html>