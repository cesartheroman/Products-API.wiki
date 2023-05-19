
<h2><strong>Log</strong></h2>
<h3>9:30am- Today I’ll be looking to finish the last route, <code>PUT</code> and then start looking into testing all my queries a bit more formally and optimizing them. If time permits, once I’ve optimized my queries to under 50ms I’ll move on to stress testing my service in development.</h3>
<h3>Challenge/Motivation</h3>
<ul>
<li>
<p>[x]  <code>PUT products/:product_id</code>-- update or replace a product given the ID</p>
<p>Parameters</p>


Parameter | Type | Description
-- | -- | --
product_id | integer | Required ID of the Product requested


<p>Response</p>
<p><code>Status: 200 OK</code></p>
</li>
<li>
<p>[ ]  <strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong>DBMS Testing:</strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong> Optimize queries to read all under 50ms as baseline</p>
<ul>
<li>[ ]  Craft queries to use records within last 10% of dataset</li>
<li>[ ]  Stretch goal of 10ms per query.</li>
</ul>
</li>
<li>
<p>[ ]  <strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong>Service Testing:</strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong> Stress test service up to 1K RPS in development using Artillery</p>
<ul>
<li>[ ]  Scale incrementally from 1 to 100 to 1K RPS</li>
<li>[ ]  Measure RPS, Latency, Throughput, and Error rate for each request for each route using New Relic</li>
</ul>
</li>
<li>
<p>[ ]  Write unit tests and integration tests to cover working service.</p>
<ul>
<li>[ ]  Write unit tests to confirm your server side logic.</li>
<li>[ ]  Create integration tests to identify connection issues.</li>
<li>[ ]  <em>Consider using SuperTest</em></li>
</ul>
</li>
<li>
<p>[ ]  Integrate front end with API (Maybe)</p>
<ul>
<li>[ ]  Confirm that your new API successfully replaces all functionality of the legacy system.</li>
</ul>
</li>
</ul>
<h3>Actions Taken</h3>
<p>So I was able to finish the <code>PUT</code> route which consists of updating the product and what I thought would also have to include a space for features.</p>
<p>Additionally, while the <code>POST</code>, <code>PUT</code>, and <code>DELETE</code> routes where not required in the initial specs, if I didn’t include them I would only have <code>GET</code> routes, which in a REST API, it seemed silly to only have only the R out of CRUD represented. If time allows, maybe explore adding additional CRUD for the different entities, ie: for styles, related, features, etc.</p>
<h3>Results Observed</h3>
<p>Though my <code>PUT</code> request to <code>/products/:product_id</code> was run on my test tables, it still showed as running in ~305ms, so def room for optimization.</p>

![Screenshot 2023-05-19 at 9 20 43 AM](https://github.com/cesartheroman/Products-API/assets/60380027/f8832d53-af94-4b50-bba9-f7674c3a300f)
