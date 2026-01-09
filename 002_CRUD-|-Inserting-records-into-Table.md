<html><head></head><body><h2>Lecture Topic: Viewing Table Schema &amp; Inserting Data (Practical)</h2><p>This lecture explains <strong>how to check table structure</strong> and <strong>insert data into a table</strong> using SQL.</p><hr><h2>Step 1: View Table Schema Using <code inline="">DESCRIBE</code></h2><ul><li><p>To check how a table was created and what <strong>columns and data types</strong> it has, use:</p></li></ul><pre><code class="language-sql">DESCRIBE table_name;
</code></pre><h3>Example</h3><pre><code class="language-sql">DESCRIBE employee_info;
</code></pre><h3>Output Information</h3><ul><li><p>Column names</p></li><li><p>Data types (e.g., VARCHAR, INT)</p></li><li><p>Nullability (if column allows NULL)</p></li><li><p>Any constraints (e.g., PRIMARY KEY) – discussed later</p></li><li><p>Default values (if any)</p></li></ul><h3>Important Notes</h3><ul><li><p>Default behavior: Columns allow <strong>NULL values</strong> unless specified otherwise</p></li><li><p>Constraints like <code inline="">NOT NULL</code> or default values will be added later when learning <strong>database testing</strong></p></li></ul><hr><h2>Step 2: Plan Data to Insert</h2><p>Example Employee Records:</p>
<table>
<th>
<td>Name</td><td>ID</td><td>Location</td><td>Age</td>
</th>
<tr>
<td>Sam</td><td>1</td><td>New Jersey</td><td>21</td>
</tr>
<tr>
<td>Lamb</td><td>2</td><td>New York</td><td>22</td>
</tr>
<tr>
<td>Iris</td><td>3</td><td>Florida</td><td>23</td>
</tr>
<tr>
<td>Lucy</td><td>4</td><td>Charlotte</td><td>24</td>
</tr>
</table>

<hr><h2>Step 3: Insert Data – Basic Syntax</h2><pre><code class="language-sql">INSERT INTO table_name (column1, column2, column3, ...)
VALUES (value1, value2, value3, ...);
</code></pre><h3>Important Note</h3><ul><li><p>Strings must be enclosed in <strong>single quotes</strong> (<code inline="">' '</code>) in SQL</p></li><li><p>Numbers do not need quotes</p></li></ul><hr><h2>Step 4: Insert Example Data</h2><pre><code class="language-sql">INSERT INTO employee_info (name, id, location, age)
VALUES ('Sam', 1, 'New Jersey', 21);

INSERT INTO employee_info (name, id, location, age)
VALUES ('Lamb', 2, 'New York', 22);

INSERT INTO employee_info (name, id, location, age)
VALUES ('Iris', 3, 'Florida', 23);

INSERT INTO employee_info (name, id, location, age)
VALUES ('Lucy', 4, 'Charlotte', 24);
</code></pre><h3>Execution Notes</h3><ul><li><p>Select each query or multiple queries and click <strong>Execute / Run</strong></p></li><li><p>Output shows <strong>1 row affected</strong> for each successful insert</p></li><li><p>All records are now stored in the <code inline="">employee_info</code> table</p></li></ul><hr><h2>Step 5: Key Takeaways</h2><ul><li><p>Use <code inline="">DESCRIBE</code> to <strong>view table schema</strong> before inserting data</p></li><li><p>Strings must be in <strong>single quotes</strong> to avoid errors</p></li><li><p>Numbers can be inserted directly</p></li><li><p>Multiple rows can be inserted one by one or using <strong>batch insert queries</strong></p></li><li><p>This forms the <strong>initial dataset</strong> for practicing queries and database testing</p></li></ul><hr><h2>Next Steps</h2><ul><li><p>Learn <strong>how to retrieve data</strong> using <code inline="">SELECT</code> queries</p></li><li><p>Apply conditions and filters</p></li><li><p>Practice queries for <strong>database testing scenarios</strong></p></li></ul></body></html>