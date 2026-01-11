<html><head></head><body><h1>Deleting Data and Databases in SQL</h1><h2>Lecture Title</h2><p><strong>Deleting Rows, Modifying Tables, and Dropping Databases</strong></p><hr><h2>1. Dropping a Column vs Deleting a Row</h2><h3>🔹 Drop (Column)</h3><ul><li><p>Used to <strong>remove a column completely</strong> from a table</p></li><li><p>This changes the <strong>table structure (schema)</strong></p></li></ul><pre><code class="language-sql">ALTER TABLE employee_info DROP gender;
</code></pre><hr><h3>🔹 Delete (Row)</h3><ul><li><p>Used to <strong>remove complete rows (records)</strong> from a table</p></li><li><p>This changes only the <strong>data</strong>, not the structure</p></li></ul><hr><h2>2. Deleting a Row from a Table (Very Important Interview Question)</h2><h3>🔑 Scenario</h3><ul><li><p>An employee has left the company</p></li><li><p>You need to <strong>delete the employee record completely</strong></p></li></ul><h3>✅ SQL Command Used</h3><pre><code class="language-sql">DELETE FROM table_name
WHERE condition;
</code></pre><hr><h3>📌 Example</h3><p>Delete an employee whose name is <code inline="">lam</code>:</p><pre><code class="language-sql">DELETE FROM employee_info
WHERE name = 'lam';
</code></pre><h3>✔ What Happens</h3><ul><li><p>SQL checks for rows where <code inline="">name = 'lam'</code></p></li><li><p>If found, <strong>that entire row is deleted</strong></p></li><li><p>Output shows:</p><ul><li><p><code inline="">1 row affected</code> → deletion successful</p></li></ul></li></ul><hr><h3>🔍 Verify the Deletion</h3><pre><code class="language-sql">SELECT * FROM employee_info;
</code></pre><ul><li><p>The deleted record will no longer appear</p></li><li><p>Row count will be reduced</p></li></ul><hr><h2>3. Why WHERE Clause Is Mandatory</h2><p>⚠️ <strong>Important Warning</strong></p><pre><code class="language-sql">DELETE FROM employee_info;
</code></pre><ul><li><p>This will delete <strong>ALL rows from the table</strong></p></li><li><p>Use <code inline="">WHERE</code> carefully to avoid data loss</p></li></ul><hr><h2>4. Quick Comparison (Revision)</h2>
Operation | Command | Affects
-- | -- | --
Update data | UPDATE | Table data
Delete row | DELETE | Table data
Add column | ALTER ADD | Table structure
Modify column | ALTER MODIFY | Table structure
Drop column | ALTER DROP | Table structure

<hr><h2>5. Deleting an Entire Database</h2><h3>⚠️ Important</h3><ul><li><p>A database contains <strong>tables</strong></p></li><li><p>Dropping a database deletes <strong>all tables and data</strong> permanently</p></li></ul><hr><h3>✅ Steps</h3><h4>1️⃣ Create a Sample Database</h4><pre><code class="language-sql">CREATE DATABASE sample;
</code></pre><h4>2️⃣ Use the Database (MySQL)</h4><pre><code class="language-sql">USE sample;
</code></pre><h4>3️⃣ Drop the Database</h4><pre><code class="language-sql">DROP DATABASE sample;
</code></pre><p>✔ Database is deleted completely</p><hr><h2>6. Key Takeaways</h2><ul><li><p><code inline="">DELETE</code> → removes <strong>rows (records)</strong></p></li><li><p><code inline="">DROP</code> → removes <strong>columns, tables, or databases</strong></p></li><li><p><code inline="">ALTER</code> → changes <strong>table structure</strong></p></li><li><p>Always use <code inline="">WHERE</code> with <code inline="">DELETE</code></p></li><li><p>Dropping a database deletes everything in one shot</p></li></ul><hr><p>✅ This lecture completes <strong>Update, Delete, Alter, Drop, and Modify</strong> concepts.</p><p>➡️ Next: We will go deeper into <strong>SQL queries and advanced commands</strong></p></body></html>