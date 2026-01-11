<html><head></head><body><h1>SQL WHERE Clause – Filtering Data with Conditions</h1><h2>Lecture Title</h2><p><strong>Using WHERE with AND &amp; OR Operators</strong></p><hr><h2>1. Why WHERE Clause Is Needed</h2><ul><li><p><code inline="">SELECT</code> fetches data</p></li><li><p><code inline="">WHERE</code> filters data based on conditions</p></li><li><p>Used when you need <strong>specific records</strong>, not all rows</p></li></ul><hr><h2>2. Basic WHERE Clause</h2><h3>Question</h3><p>Get employee names who are from <strong>New York</strong>.</p><h3>Query</h3><pre><code class="language-sql">SELECT name
FROM employee_info
WHERE location = 'New York';
</code></pre><p>✔ Filters rows where location is New York and displays names only</p><hr><h2>3. WHERE with AND Operator</h2><h3>Scenario</h3><p>Get employee names:</p><ul><li><p>Location should be <strong>New York</strong></p></li><li><p>Age should be <strong>greater than 23</strong></p></li></ul><h3>Query</h3><pre><code class="language-sql">SELECT name
FROM employee_info
WHERE location = 'New York'
AND age &gt; 23;
</code></pre><h3>Explanation</h3><ul><li><p><code inline="">AND</code> means <strong>both conditions must be true</strong></p></li><li><p>If even one condition fails, row is not selected</p></li></ul><hr><h3>Why No Output?</h3><ul><li><p>Only employee in New York has age = 22</p></li><li><p>Condition <code inline="">age &gt; 23</code> fails</p></li><li><p>Result → <strong>No rows returned</strong></p></li></ul><hr><h3>Modified Condition</h3><pre><code class="language-sql">SELECT name
FROM employee_info
WHERE location = 'New York'
AND age &gt; 13;
</code></pre><p>✔ Now record matches and output is returned</p><hr><h2>4. WHERE with OR Operator</h2><h3>Scenario</h3><p>Get employee names:</p><ul><li><p>From <strong>Florida</strong> and age <strong>less than 23</strong></p></li><li><p><strong>OR</strong> from <strong>Charlotte</strong> (location only)</p></li></ul><hr><h3>Query</h3><pre><code class="language-sql">SELECT name
FROM employee_info
WHERE (location = 'Florida' AND age &lt; 23)
OR location = 'Charlotte';
</code></pre><hr><h3>Explanation</h3><ul><li><p><code inline="">AND</code> → both conditions must match</p></li><li><p><code inline="">OR</code> → either condition can match</p></li><li><p>Brackets control <strong>priority of execution</strong></p></li></ul><hr><h2>5. Understanding the Result</h2><ul><li><p>Florida employees:</p><ul><li><p>Age must be less than 23</p></li></ul></li><li><p>If no Florida employee matches</p></li><li><p>SQL checks second condition:</p><ul><li><p>Location = Charlotte</p></li></ul></li></ul><p>✔ Employee from Charlotte is selected</p><hr><h2>6. AND vs OR (Important Interview Topic)</h2>
Operator | Meaning
-- | --
AND | All conditions must be true
OR | Any one condition can be true

<hr><h2>7. Best Practice for Writing Queries</h2><ul><li><p>Read the question carefully</p></li><li><p>Break it into <strong>small conditions</strong></p></li><li><p>Convert each condition into SQL</p></li><li><p>Use brackets <code inline="">()</code> for clarity</p></li></ul><hr><h2>8. Key Takeaways</h2><ul><li><p><code inline="">WHERE</code> filters rows</p></li><li><p><code inline="">AND</code> applies <strong>multiple mandatory conditions</strong></p></li><li><p><code inline="">OR</code> applies <strong>optional conditions</strong></p></li><li><p>Brackets improve readability and accuracy</p></li></ul><hr><p>➡️ Next Topic: <strong>Comparison Operators (=, &gt;, &lt;, &gt;=, &lt;=, !=)</strong></p></body></html>