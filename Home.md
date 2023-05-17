<h1>System Design Capstone Engineering Journal</h1>
<p>This journal details the decisions I made, the tests I conducted, the observations recorded, and the directions I took while building out an API for Project Greenfield.</p>
<h1>Objectives</h1>
<ul>
<li>[x]  Transform the existing application data and load it into the database</li>
<li>[x]  Containerize application for later deployment in AWS</li>
<li>[x]  Design and build an API server to provide data to the client in the format specified by the API documentation
<ul>
<li>[x]  Define API routes and 5 architecture layers: app → routes → controllers → model → persistence</li>
<li>[ ]  Figure out and optimize SQL implementation details for queries</li>
<li>[ ]  TESTS!</li>
</ul>
</li>
<li>[ ]  Optimize your individual service by analyzing query times and server responses
<ul>
<li>[ ]  All read queries should run in under 50ms, ideally 10ms</li>
<li>[ ]  Deploy and scale this service to support (a minimum of) 100 requests per second on EC2 using a t2.micro instance.</li>
<li>[ ]  Stretch goal of 200 and up (might need to add second t2.micro instance)</li>
</ul>
</li>
<li>[ ]  Deploy your service and integrate it successfully with the FEC web application</li>
<li>[ ]  Measure and improve the performance of your service at scale</li>
<li>[ ]  Work as a team and scale your application's architecture to support loads up to tens of thousands of requests per second.</li>
</ul>
<h1>4/24 Day 1 <strong>Overview</strong></h1>
<p>Today was the first day of the project. I spent the morning reviewing expectations and diving into my work...****</p>
<h2><strong>Log</strong></h2>
<h3>11:00am - Designed Schema/looked at CSVs</h3>
<h3>Challenge/Motivation</h3>
<p>Given the challenge of rebuilding the API for the project, I started by identifying what data needed to be stored. From there, I worked to design how this could fit within my RDBMS.</p>
<p>Opening up the CSV files proved to be a challenge in and of itself, given that we’re talking about a combined amount of ~4.7GBS worth of memory in order to open all the files. I opened each one individually and took screenshots of them to later reference.</p>
<p><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong>Features CSV: 2,218,658 rows —fastest to open? 20.6sec</strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></p>
<p><img src="https://s3-us-west-2.amazonaws.com/secure.notion-static.com/829a8a22-b7d2-41e3-80b0-69abc9fe2da4/Screenshot_2023-04-24_at_12.10.09_PM.png" alt="Screenshot 2023-04-24 at 12.10.09 PM.png"></p>
<p><strong><strong><strong><strong><strong><strong>Products CSV: 1,000,012 rows</strong></strong></strong></strong></strong></strong></p>
<p><img src="https://s3-us-west-2.amazonaws.com/secure.notion-static.com/358f91e5-3242-4fa3-b85a-858030122b63/Screenshot_2023-04-24_at_11.43.08_AM.png" alt="Screenshot 2023-04-24 at 11.43.08 AM.png"></p>
<p><strong><strong><strong><strong><strong><strong><strong>Photos CSV: 13,463,544 rows</strong></strong></strong></strong></strong></strong></strong></p>
<p><img src="https://s3-us-west-2.amazonaws.com/secure.notion-static.com/42a761d4-618b-436c-ab5b-8397666fd82e/Screenshot_2023-04-24_at_12.05.16_PM.png" alt="Screenshot 2023-04-24 at 12.05.16 PM.png"></p>
<p><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong><strong>Styles CSV: 1,048,577 rows 20.99sec</strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></strong></p>
<p><img src="https://s3-us-west-2.amazonaws.com/secure.notion-static.com/f5dc2af0-675d-4cd5-9a43-a2eb0b0a14c0/Screenshot_2023-04-24_at_12.37.30_PM.png" alt="Screenshot 2023-04-24 at 12.37.30 PM.png"></p>
<p><strong><strong><strong><strong><strong><strong><strong><strong><strong>Related CSV: 4,510,018 rows</strong></strong></strong></strong></strong></strong></strong></strong></strong></p>
<p><img src="https://s3-us-west-2.amazonaws.com/secure.notion-static.com/8425f979-b458-465c-8e54-ead3248eb68c/Screenshot_2023-04-24_at_12.38.44_PM.png" alt="Screenshot 2023-04-24 at 12.38.44 PM.png"></p>
<p><strong>SKUS CSV: 26,961,740 Rows</strong></p>
<p><img src="https://s3-us-west-2.amazonaws.com/secure.notion-static.com/f8b0108c-9729-4ae9-8559-af05cf723c8c/Screenshot_2023-05-11_at_10.42.53_AM.png" alt="Screenshot 2023-05-11 at 10.42.53 AM.png"></p>
<p>Once I had been able to check out each CSV and start finding out each’s relation to their other tables I was able to create an initial diagram of my data models.</p>
<p><a href="https://www.notion.so/Atelier-Products-API-ac90fdc815614c58bd0ca494b4a921c7">Atelier Products API</a></p>
<p><strong><strong><strong><strong>Initial take aways:</strong></strong></strong></strong></p>
<ul>
<li>I noticed that none of the CSVs followed a consistent header naming pattern. IE: Features had 2 header columns that started with the number 1, and Fabric and Canvas were both capitalized</li>
<li>styles had more consistency but productId didn’t follow the text_text pattern the other column headers had</li>
<li>Photos had a similar problem with styleId</li>
<li>Products was more uniform</li>
</ul>
<p>Knowing this, I’m going to have to do a couple of things:</p>
<ul>
<li>Normalize the CSVs somehow. Meaning running some sort of ETL process so that my headers and columns are all matching</li>
<li>After normalizing the data,  I can go ahead and import it to my PostgreSQL DB</li>
</ul>
<h3>Actions Taken</h3>
<p>I designed a schema with 5 tables to hold the needed data. The schema I decided on ended up being this:</p>
<p><img src="https://s3-us-west-2.amazonaws.com/secure.notion-static.com/80c04d54-7aca-42ce-8bbe-0b1909ac6e39/Screenshot_2023-04-24_at_12.53.49_PM.png" alt="Screenshot 2023-04-24 at 12.53.49 PM.png"></p>
<p>After that I ended up deciding to containerize my app using docker compose to spin up my api and my postgres db as well. I ran into some complications similar to those I encountered with setting up postgres with Django, and kept getting errors:</p>
<pre><code class="language-jsx">Error: connect ECONNREFUSED 127.0.0.1:5432 at TCPConnectWrap.afterConnect [as oncomplete] (node:net:1494:16) 
{ errno: -111,
	code: 'ECONNREFUSED',
	syscall: 'connect',
	address: '127.0.0.1',
	port: 5432
}
</code></pre>
<p>And just like in Django, the reason I couldn’t connect to postgres was because I hadn’t designate the host name to be “DB” like I had named the service in my <code>docker-compose.yml</code> file:</p>
<pre><code class="language-jsx">version: '3.9'

services:
  api:
    container_name: products-api
    build:
      context: .
    command: npm run dev
    ports:
      - 3000:3000
    volumes:
      - ./:/server
    depends_on:
      - db

  db:
    image: postgres:15.2-alpine
    restart: always
    volumes:
      - postgres_data:/var/lib/postgresql/data
    ports:
      - 5432:5432
    environment:
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: ${POSTGRES_DB}

volumes:
  postgres_data:
</code></pre>
<pre><code class="language-jsx">// database/index.ts

import { Client } from 'pg';

export const testConnection = () =&gt; {
  const client = new Client({
    host: process.env.POSTGRES_HOST, // db in .env file
    user: process.env.POSTGRES_USER,
    password: process.env.POSTGRES_PASSWORD,
    database: process.env.POSTGRES_DATABASE,
    port: process.env.POSTGRES_PORT,
  });

  client.connect();

  client.query('SELECT $1::text as message', ['Hello world!'], (err, res) =&gt; {
    console.log(err ? err.stack : res.rows[0].message); // Hello World!
    client.end();
  });
};
</code></pre>
<h3>Results Observed</h3>
<p>So I was successfully able to containerize both my api service and my db into a <code>docker-compose</code> container. I was also able to successfully connect my Postgres instance running in the container with the api as well. The only hiccup was in not being able to connect, because I wasn’t including the <code>host</code> and setting it as the service name in the <code>docker-compose</code> file which I had named <code>db</code>. Once I fixed that in my <code>.env</code> file everything worked!</p>
<p><a href="https://gist.github.com/trentgoing/409c2d76ce8e187e2132e45d9bed4605">Greenfield API Documentation</a></p>
<h1>4/25 Day 2 <strong>Overview</strong></h1>
<h2><strong>Log</strong></h2>
<h3>9:30am - Started looking into what I needed in order to run an ETL process to transform and load my CSV files into my containerized Postgres instance.</h3>
<h3>Challenge/Motivation</h3>
<p>Now that I’ve got my project containerized I need to start looking into how to do my ETL process. A couple of things I’ve heard that will probably aid me are using <code>Node Streams</code>, some sort of CSV parser maybe, and utilizing some sort of transforming library or something of the sort.</p>
<p>I imagine this will all happen concurrently with the data being passed into postgres. So I need to find a way to maybe do a sample CSV first and observe how it goes before I try to do an entire CSV. Or perhaps do one of the smaller ones like related or styles.</p>
<h3>Actions Taken</h3>
<p>First, I installed the package <code>csv-parser</code> since that would allow me to read and pipe the csv into JS and ran their little “hello world” type of tutorial function:</p>
<pre><code class="language-jsx">import csv from 'csv-parser';
import fs from 'fs';

const result: string[] = [];

fs.createReadStream('./server/utils/data.csv')
  .pipe(csv())
  .on('data', (data) =&gt; result.push(data))
  .on('end', () =&gt; console.log(result));
</code></pre>
<p>&lt;aside&gt;
💡 I lost a little time because my <code>ts-node</code> command wouldn’t run this file because it said it wasn’t installed. I’m not sure why, because it definitely is, but I ended having to run <code>npx ts-node</code>. Apparently it’s because <code>npx</code> is a tool that now comes with npm that allows you to run binaries that are local to the project from the command line (or fetched remotely). It seem that running <code>ts-node</code> by itself is a global call, and since I don’t have it installed globally (and it looks like I shouldn’t) <code>npx</code> is the preferred approach.</p>
<p>&lt;/aside&gt;</p>
<p>Second, I need to have an outline of how I’m going to run this ETL process. Here is my rough outline:</p>
<ul>
<li>[x]  Successfully read a sample CSV</li>
<li>[x]  Successfully transform the sample CSV in any way</li>
<li>[ ]  Successfully transform the CSV in a custom way (ie: change the header rows)</li>
<li>[ ]  Successfully normalize sample CSV, (ie: there might be null values in the cells of the CSV that shouldn’t be there)</li>
<li>[ ]  Successfully import a small test CSV through all previous steps and import them to Postgres</li>
<li>[ ]  Successfully import a cleaned version of <code>features</code>, the smallest CSV of the actual data, into Postgres</li>
<li>[ ]  Import the rest of the CSVs into Postgres</li>
</ul>
<h3>Results Observed</h3>
<p>Was able to complete 2 out of the three to-dos. Will continue tomorrow</p>
<p><a href="https://github.com/tsconfig/bases/">GitHub - tsconfig/bases: Hosts TSConfigs to extend in a TypeScript app, tuned to a particular runtime environment</a></p>
<h1>4/26 Day 3 <strong>Overview</strong></h1>
<h2><strong>Log</strong></h2>
<h3>1pm -Late start to the day, look into how to finish ETL process</h3>
<h3>Challenge/Motivation</h3>
<ul>
<li>[x]  Successfully transform the CSV in a custom way (ie: change the header rows)</li>
<li>[ ]  Successfully normalize sample CSV, (ie: there might be null values in the cells of the CSV that shouldn’t be there)</li>
<li>[ ]  Successfully import a small test CSV through all previous steps and import them to Postgres</li>
<li>[ ]  Successfully import a cleaned version of <code>features</code>, the smallest CSV of the actual data, into Postgres</li>
<li>[ ]  Import the rest of the CSVs into Postgres</li>
</ul>
<h3>Actions Taken</h3>
<p>Got pretty stuck figuring out how to use different csv parser packages, but in the end I ended up opting for simply using the Transform function within node streams to make my csv transformations.</p>
<p>&lt;aside&gt;
💡 I ended up not using the built in <code>Transform</code> class from within <code>node:stream</code> since <code>csv</code> had their own implementation of <code>Transform</code> within the package that extended the class and gave me more flexibility and ease of use. Additionally, because I used the <code>csv-parser</code> package to read and transform my headers from the csv directly on the first <code>pipe()</code> call, it converted it to JSON and then which I was able to convert back to JSON strings using the <code>transform</code> function in <code>csv</code>.</p>
<p>&lt;/aside&gt;</p>
<h3>Results Observed</h3>
<p>One of the biggest pains in the ass was getting the SQL format correct for creating a new table, I kept including a trailing comma it seems, and postgres was not happy with me because of it.</p>
<h1>4/27 Day 4 <strong>Overview</strong></h1>
<h2><strong>Log</strong></h2>
<h3>9am- I figured I should first try to copy over the csv files into postgres and see how that goes. From there I could then figure out how to normalize, etc.</h3>
<h3>Challenge/Motivation</h3>
<ul>
<li>[x]  Import csv from local to dockerized postgres instance</li>
<li>[x]  Successfully normalize sample CSV, (ie: there might be null values in the cells of the CSV that shouldn’t be there)</li>
<li>[x]  Successfully import a small test CSV through all previous steps and import them to Postgres</li>
<li>[x]  Successfully import a cleaned version of <code>features</code>, the smallest CSV of the actual data, into Postgres</li>
<li>[ ]  Import the rest of the CSVs into Postgres</li>
</ul>
<h3>Actions Taken</h3>
<p>Tried to copy over files from local machine to docker in order to have the referencable within my docker container. It took a bit, but finally was able to manage it by using the <code>docker cp &lt;filename&gt; &lt;containerId&gt;:&lt;name&gt;</code> but after that I kept getting errors that said:</p>
<pre><code class="language-jsx">ERROR:  invalid input syntax for type integer: &quot;2,1,Buttons,Brass&quot;
CONTEXT:  COPY features, line 1, column id: &quot;2,1,Buttons,Brass&quot;
</code></pre>
<p>Because  the line “2,1,Buttons,Brass” was one big string vs individual strings, so I guess the error is correct. Next thing I’ll try is to manually change the csv and try this again.</p>
<p>Welp NEVERMIND ALL I NEEDED TO DO WAS ADD THE DELIMITER!</p>
<pre><code class="language-jsx">\\copy features FROM 'features.csv' DELIMITER ',';

</code></pre>
<h3>Results Observed</h3>
<p>I realized that the features aren’t what I thought there were. My mental model was that the features had two properties, <code>Fabric</code> and <code>Canvas</code> but it’s actually <code>feature</code> <code>value</code></p>
<p>FINALLY WAS ABLE TO GET MY FEATURES CSV INTO POSTGRES!!!!!!!!!!!</p>
<p>This is why my CSV Parser looks like:</p>
<pre><code class="language-jsx">import fs from 'node:fs';
import path from 'path';

import { transform } from 'csv';
import csv from 'csv-parser';

const readStream = fs.createReadStream(
  path.join(__dirname + '../../../data/features.csv')
);

const writeStream = fs.createWriteStream(
  path.join(__dirname + '../../../data/transformedFeatures.csv')
);

const transformer = transform((data) =&gt; {
  const stringifiedData: string[] = [];
  const jsonParsedData = [];
  const result = [];

  stringifiedData.push(JSON.stringify(data));

  for (let row of stringifiedData) {
    jsonParsedData.push(JSON.parse(row));
  }

  for (let featureObj of jsonParsedData) {
    let { id, product_id, feature, value, ...rest } = featureObj;
    if (value.includes(',')) {
      value = value.split(',').join('');
    }
    result.push(`${id}, ${product_id}, ${feature}, ${value}\\n`);
  }

  return result.join('\\n');
});

readStream
  .pipe(csv(['id', 'product_id', 'feature', 'value']))
  .pipe(transformer)
  .pipe(writeStream);
</code></pre>
<h1>4/28 Day 5 <strong>Overview</strong></h1>
<h2><strong>Log</strong></h2>
<h3>9am- I was finally able to clean and upload the features csv into my postgres instance. Now it’s time to get the rest of the CSVs loaded in so that I can finally begin actually building out the API routes + queries.</h3>
<h3>Challenge/Motivation</h3>
<ul>
<li>[ ]  Create cleaner util functions for each CSV:
<ul>
<li>[x]  <code>styles</code></li>
<li>[x]  <code>products</code></li>
<li>[x]  <code>related</code></li>
<li>[ ]  <code>photos</code></li>
</ul>
</li>
<li>[ ]  Import the rest of the CSVs into Postgres
<ul>
<li>[x]  products</li>
<li>[x]  styles</li>
<li>[x]  related</li>
<li>[ ]  photos</li>
</ul>
</li>
</ul>
<h3>Actions Taken</h3>
<p>So I was able to finish the CSV cleaner for products as well but kept on bumping on to an error:</p>
<pre><code class="language-jsx">ERROR:  extra data after last expected column
</code></pre>
<p>Even though I knew I had mapped the exact number of header fields with data fields. I spent about 1-2 hours stuck on this problem and it was solved by adding <code>CSV</code> to my copy command. WHY? I DON’T KNOW when the previous command worked well for me</p>
<pre><code class="language-jsx">\\copy products FROM 'products.csv' DELIMITER ',' CSV;
</code></pre>
<p>Command to run my CSV cleaner functions:</p>
<pre><code class="language-jsx">npx ts-node server/utils/stylesCleaner.ts
</code></pre>
<p><a href="https://stackoverflow.com/questions/26701735/extra-data-after-last-expected-column-while-trying-to-import-a-csv-file-into-p">&quot;extra data after last expected column&quot; while trying to import a csv file into postgresql</a></p>
<h3>Results Observed</h3>
<p>I was able to successfully import my products csv, but I was required to use the TEXT option for the description instead of VARCHAR(255) cause the decription text was too long for varchar.</p>
<p><strong>My ETL Process:</strong></p>
<ol>
<li>
<p>Create a <code>cleaner</code> function to read, transform, and then write for each CSV.</p>
<ol>
<li>I broke this down into smaller steps:
<ol>
<li>
<p>Create a <code>testCSV.csv</code> with the first 10-30 rows of data from the original CSV.</p>
</li>
<li>
<p>Create the table for the CSV entitiy, ie: products, features, etc.</p>
</li>
<li>
<p>Run the cleaning function through the <code>testCSV.csv</code> and then produce a <code>clean_CSV.csv</code></p>
</li>
<li>
<p>Copy the <code>clean_CSV.csv</code> over to my docker container so that my PostgreSQL instance can have access to it by running:</p>
<pre><code class="language-jsx">docker cp /path/to/local/clean_csv.csv containerName:csvName.csv
</code></pre>
</li>
<li>
<p>Once the CSV was loaded into the container and accessible by Postgres, I was able to copy over the CSV by running:</p>
<pre><code class="language-jsx">\\copy table FROM 'clean_CSV.csv' DELIMITER ',' CSV;
//the CSV option seems to depend, but i'll test to see if
//i can use it all the time. For features didn't need it.
//EDIT: used it with features so lets keep it as standard
</code></pre>
</li>
<li>
<p>From here I would check to see if I got any errors such as <code>invalid syntax</code> or <code>data too long</code> or <code>extra data after last expected column</code>. Then I could go back and try to address this within my cleaning function.</p>
</li>
<li>
<p>Once I fixed all errors I was able to read from the original CSV, not using <code>testCSV</code> and copy over the entire, now normalized, data set to Postgres.</p>
</li>
</ol>
</li>
</ol>
</li>
<li>
<p>Copy over <code>schema.sql</code> file from local to container:</p>
<pre><code class="language-jsx">docker cp /Users/davidroman/Documents/Coding/Projects/productsAPI/database/schema.sql productsapi-db-1:schema.sql
</code></pre>
</li>
<li>
<p>Run schema in Postgres:</p>
<pre><code class="language-jsx">psql -U db_user_name -d db_name -f schema.sql
</code></pre>
</li>
<li>
<p>Copy clean CSVs to container:</p>
<pre><code class="language-jsx">//products
docker cp /Users/davidroman/Documents/Coding/Projects/productsAPI/data/clean_products.csv productsapi-db-1:products.csv

//features
docker cp /Users/davidroman/Documents/Coding/Projects/productsAPI/data/clean_features.csv productsapi-db-1:features.csv

//photos
docker cp /Users/davidroman/Documents/Coding/Projects/productsAPI/data/clean_photos.csv productsapi-db-1:photos.csv

//related
docker cp /Users/davidroman/Documents/Coding/Projects/productsAPI/data/clean_related.csv productsapi-db-1:related.csv

//skus
docker cp /Users/davidroman/Documents/Coding/Projects/productsAPI/data/clean_skus.csv productsapi-db-1:skus.csv

//styles
docker cp /Users/davidroman/Documents/Coding/Projects/productsAPI/data/clean_styles.csv productsapi-db-1:styles.csv
</code></pre>
</li>
<li>
<p>Copy CSVs into Postgres:</p>
<pre><code class="language-json">//products
\\copy products FROM 'products.csv' DELIMITER ',' CSV;

//features
\\copy features FROM 'features.csv' DELIMITER ',' CSV;

//related
\\copy related FROM 'related.csv' DELIMITER ',' CSV;

//styles
\\copy styles FROM 'styles.csv' DELIMITER ',' CSV;

//skus
\\copy skus FROM 'skus.csv' DELIMITER ',' CSV;

//photos
\\copy photos (styles_id,url,thumbnail_url) FROM 'photos.csv' DELIMITER ',' CSV;\\dt
</code></pre>
</li>
</ol>
<h1>5/10 Day 6 <strong>Overview</strong></h1>
<h2><strong>Log</strong></h2>
<h3>2pm- After taking a week off to move into my new apartment, let’s try to finish the rest of the CSV cleaning and building out the stub routes for the API</h3>
<h3>Challenge/Motivation</h3>
<ul>
<li>[x]  Create cleaner util functions for each CSV:
<ul>
<li>[x]  <code>photos</code></li>
</ul>
</li>
<li>[x]  Import the rest of the CSVs into Postgres
<ul>
<li>[x]  photos</li>
</ul>
</li>
</ul>
<h3>Actions Taken</h3>
<p>When I went to run my cleaning function on the photos, i got the following error:</p>
<pre><code class="language-jsx">&lt;--- JS stacktrace ---&gt; FATAL ERROR: Ineffective mark-compacts near heap limit Allocation failed - JavaScript heap out of memory
</code></pre>
<p>So I looked around and found this helpful stackoverflow answer:</p>
<p><a href="https://stackoverflow.com/questions/53230823/fatal-error-ineffective-mark-compacts-near-heap-limit-allocation-failed-javas">FATAL ERROR: Ineffective mark-compacts near heap limit Allocation failed - JavaScript heap out of memory in Ionic 3</a></p>
<p>Basically I needed to manually allocate more memory for node and ran the command suggested:</p>
<pre><code class="language-jsx">export NODE_OPTIONS=&quot;--max-old-space-size=8192&quot;
</code></pre>
<p>However, when I successfully ran the function, I noticed that I had less rows than the original CSV of 13,463,554. So I thought perhaps I ran out of memory again, but without an error this time. So I decided to allocate more memory and ran:</p>
<h3>Results Observed</h3>
<p>I noticed that I ended up having fewer rows than the original, to be exact: 178 rows missing. After digging into it a bit more and getting an error from postgres when I tried to copy in the CSV, it seemed that something must be malformed in my CSV.</p>
<p>Lo and behold it was!</p>
<p><img src="https://s3-us-west-2.amazonaws.com/secure.notion-static.com/2ad7effc-587e-496c-ab85-f7f4685fdb8d/Screenshot_2023-05-04_at_4.50.53_PM.png" alt="Screenshot 2023-05-04 at 4.50.53 PM.png"></p>
<p>In lines 305 and 327, there was a weird break that I couldn’t figure out why. Turns out that the previous values were missing an ending <code>“</code>.</p>
<p>However, I also noticed that the IDs within the CSV were inconsistent (ie not all sequential, jumping up from 5 to 10 or 1 and not all unique). Though there is not real way for me to truly know, I also suspect some duplicates as well. Regardless the way I ended up dealing with this was using the postgres table to auto assign sequential IDs and just import the rest of the columns like so:</p>
<pre><code class="language-jsx">\\copy photos (style_id,url,thumbnail_url) FROM 'photosTest.csv' DELIMITER ',' CSV;
</code></pre>
<p>Turns out that due to missing parentheses, it was corrupting the rest of my csv file at the time of trying to import it to postgres. So after spending 2 more days trying to figure out a way normalize the quotes in the CSV file, I decided to use the <code>node-csv</code> package in order to skip error causing lines and process the majority of rows that didn’t cause an error. What basically happened, is that because on line 49, there was a missing closing parenthesis, it chunked the rest of the rows into one data object with the rest of the keys holding the rest of the data. I just wasn’t able to figure out how to successfully parse out the rest of the rows and so I’ll just be skipping them so that it doesn’t corrupt the rest of my data.</p>
<p>Ultimately I only lost 11 rows of data as I successfully imported 13,463,533 rows out of the original 13,463,544.</p>
<h1>5/11 Day 7 <strong>Overview</strong></h1>
<h2><strong>Log</strong></h2>
<h3>9am- Start planning out what route and CRUD operations I’ll need for the API. However, also realize I need the SKUs CSV. So need to create the cleaner function and import it into Postgres.</h3>
<h3>Challenge/Motivation</h3>
<ul>
<li>[x]  Initialize API server</li>
<li>[x]  Create cleaning function for <code>skus.csv</code></li>
<li>[x]  Import <code>skus.csv</code> to postgres</li>
<li>[ ]  Define the routes expected by the API
<ul>
<li>
<p>Reference the <a href="http://mks.io/greenfield-api">API Documentation</a></p>
</li>
<li>
<p>Think of basic CRUD routes: Create, Read, Update, Delete</p>
</li>
<li>
<p>[x]  <code>GET products/list</code>-- get list of products</p>
<p>Parameters</p>


Parameter | Type | Description
-- | -- | --
page | integer | Selects the page of results to return. Default 1.
count | integer | Specifies how many results per page to return. Default 5.


<p>Response: <code>Status: 200 OK</code></p>
</li>
<li>
<p>[ ]  Integrate server and databases</p>
<ul>
<li>[ ]  Define database queries</li>
<li>[ ]  Implement needed server logic</li>
</ul>
</li>
<li>
<p>[ ]  Optimize queries to read all under 50ms as baseline</p>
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
<p>Left off on completeing delete function</p>
<h3>Results Observed</h3>
<p><code>POST /products</code> ~145ms query</p>
<p><img src="https://s3-us-west-2.amazonaws.com/secure.notion-static.com/8a9cbdaf-3ac1-4870-b5c2-10081de51360/Screenshot_2023-05-17_at_2.46.19_PM.png" alt="Screenshot 2023-05-17 at 2.46.19 PM.png"></p>
<p><code>DELETE /products/:product_id</code> ~2.76s</p>
<p><img src="https://s3-us-west-2.amazonaws.com/secure.notion-static.com/24c63304-2086-4de3-9f72-6d2b28a3482c/Screenshot_2023-05-17_at_2.46.38_PM.png" alt="Screenshot 2023-05-17 at 2.46.38 PM.png"></p>
# System Design Capstone Engineering Journal

This journal details the decisions I made, the tests I conducted, the observations recorded, and the directions I took while building out an API for Project Greenfield.

# Objectives

- [x]  Transform the existing application data and load it into the database
- [x]  Containerize application for later deployment in AWS
- [x]  Design and build an API server to provide data to the client in the format specified by the API documentation
    - [x]  Define API routes and 5 architecture layers: app → routes → controllers → model → persistence
    - [ ]  Figure out and optimize SQL implementation details for queries
    - [ ]  TESTS!
- [ ]  Optimize your individual service by analyzing query times and server responses
    - [ ]  All read queries should run in under 50ms, ideally 10ms
    - [ ]  Deploy and scale this service to support (a minimum of) 100 requests per second on EC2 using a t2.micro instance.
    - [ ]  Stretch goal of 200 and up (might need to add second t2.micro instance)
- [ ]  Deploy your service and integrate it successfully with the FEC web application
- [ ]  Measure and improve the performance of your service at scale
- [ ]  Work as a team and scale your application's architecture to support loads up to tens of thousands of requests per second.

# 4/24 Day 1 **Overview**

Today was the first day of the project. I spent the morning reviewing expectations and diving into my work...****

## **Log**

### 11:00am - Designed Schema/looked at CSVs

### Challenge/Motivation

Given the challenge of rebuilding the API for the project, I started by identifying what data needed to be stored. From there, I worked to design how this could fit within my RDBMS.

Opening up the CSV files proved to be a challenge in and of itself, given that we’re talking about a combined amount of ~4.7GBS worth of memory in order to open all the files. I opened each one individually and took screenshots of them to later reference. 

************************Features CSV: 2,218,658 rows —fastest to open? 20.6sec************************

![Screenshot 2023-04-24 at 12.10.09 PM.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/829a8a22-b7d2-41e3-80b0-69abc9fe2da4/Screenshot_2023-04-24_at_12.10.09_PM.png)

************Products CSV: 1,000,012 rows************

![Screenshot 2023-04-24 at 11.43.08 AM.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/358f91e5-3242-4fa3-b85a-858030122b63/Screenshot_2023-04-24_at_11.43.08_AM.png)

**************Photos CSV: 13,463,544 rows**************

![Screenshot 2023-04-24 at 12.05.16 PM.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/42a761d4-618b-436c-ab5b-8397666fd82e/Screenshot_2023-04-24_at_12.05.16_PM.png)

**********************Styles CSV: 1,048,577 rows 20.99sec**********************

![Screenshot 2023-04-24 at 12.37.30 PM.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/f5dc2af0-675d-4cd5-9a43-a2eb0b0a14c0/Screenshot_2023-04-24_at_12.37.30_PM.png)

******************Related CSV: 4,510,018 rows******************

![Screenshot 2023-04-24 at 12.38.44 PM.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/8425f979-b458-465c-8e54-ead3248eb68c/Screenshot_2023-04-24_at_12.38.44_PM.png)

**SKUS CSV: 26,961,740 Rows**

![Screenshot 2023-05-11 at 10.42.53 AM.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/f8b0108c-9729-4ae9-8559-af05cf723c8c/Screenshot_2023-05-11_at_10.42.53_AM.png)

Once I had been able to check out each CSV and start finding out each’s relation to their other tables I was able to create an initial diagram of my data models. 

[[Atelier Products API](https://www.notion.so/Atelier-Products-API-ac90fdc815614c58bd0ca494b4a921c7)](https://www.notion.so/Atelier-Products-API-ac90fdc815614c58bd0ca494b4a921c7)

********Initial take aways:********

- I noticed that none of the CSVs followed a consistent header naming pattern. IE: Features had 2 header columns that started with the number 1, and Fabric and Canvas were both capitalized
- styles had more consistency but productId didn’t follow the text_text pattern the other column headers had
- Photos had a similar problem with styleId
- Products was more uniform

Knowing this, I’m going to have to do a couple of things:

- Normalize the CSVs somehow. Meaning running some sort of ETL process so that my headers and columns are all matching
- After normalizing the data,  I can go ahead and import it to my PostgreSQL DB

### Actions Taken

I designed a schema with 5 tables to hold the needed data. The schema I decided on ended up being this:

![Screenshot 2023-04-24 at 12.53.49 PM.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/80c04d54-7aca-42ce-8bbe-0b1909ac6e39/Screenshot_2023-04-24_at_12.53.49_PM.png)

After that I ended up deciding to containerize my app using docker compose to spin up my api and my postgres db as well. I ran into some complications similar to those I encountered with setting up postgres with Django, and kept getting errors:

```jsx
Error: connect ECONNREFUSED 127.0.0.1:5432 at TCPConnectWrap.afterConnect [as oncomplete] (node:net:1494:16) 
{ errno: -111,
	code: 'ECONNREFUSED',
	syscall: 'connect',
	address: '127.0.0.1',
	port: 5432
}
```

And just like in Django, the reason I couldn’t connect to postgres was because I hadn’t designate the host name to be “DB” like I had named the service in my `docker-compose.yml` file:

```jsx
version: '3.9'

services:
  api:
    container_name: products-api
    build:
      context: .
    command: npm run dev
    ports:
      - 3000:3000
    volumes:
      - ./:/server
    depends_on:
      - db

  db:
    image: postgres:15.2-alpine
    restart: always
    volumes:
      - postgres_data:/var/lib/postgresql/data
    ports:
      - 5432:5432
    environment:
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: ${POSTGRES_DB}

volumes:
  postgres_data:
```

```jsx
// database/index.ts

import { Client } from 'pg';

export const testConnection = () => {
  const client = new Client({
    host: process.env.POSTGRES_HOST, // db in .env file
    user: process.env.POSTGRES_USER,
    password: process.env.POSTGRES_PASSWORD,
    database: process.env.POSTGRES_DATABASE,
    port: process.env.POSTGRES_PORT,
  });

  client.connect();

  client.query('SELECT $1::text as message', ['Hello world!'], (err, res) => {
    console.log(err ? err.stack : res.rows[0].message); // Hello World!
    client.end();
  });
};
```

### Results Observed

So I was successfully able to containerize both my api service and my db into a `docker-compose` container. I was also able to successfully connect my Postgres instance running in the container with the api as well. The only hiccup was in not being able to connect, because I wasn’t including the `host` and setting it as the service name in the `docker-compose` file which I had named `db`. Once I fixed that in my `.env` file everything worked!

[[Greenfield API Documentation](https://gist.github.com/trentgoing/409c2d76ce8e187e2132e45d9bed4605)](https://gist.github.com/trentgoing/409c2d76ce8e187e2132e45d9bed4605)

# 4/25 Day 2 **Overview**

## **Log**

### 9:30am - Started looking into what I needed in order to run an ETL process to transform and load my CSV files into my containerized Postgres instance.

### Challenge/Motivation

Now that I’ve got my project containerized I need to start looking into how to do my ETL process. A couple of things I’ve heard that will probably aid me are using `Node Streams`, some sort of CSV parser maybe, and utilizing some sort of transforming library or something of the sort. 

I imagine this will all happen concurrently with the data being passed into postgres. So I need to find a way to maybe do a sample CSV first and observe how it goes before I try to do an entire CSV. Or perhaps do one of the smaller ones like related or styles. 

### Actions Taken

First, I installed the package `csv-parser` since that would allow me to read and pipe the csv into JS and ran their little “hello world” type of tutorial function:

```jsx
import csv from 'csv-parser';
import fs from 'fs';

const result: string[] = [];

fs.createReadStream('./server/utils/data.csv')
  .pipe(csv())
  .on('data', (data) => result.push(data))
  .on('end', () => console.log(result));
```

<aside>
💡 I lost a little time because my `ts-node` command wouldn’t run this file because it said it wasn’t installed. I’m not sure why, because it definitely is, but I ended having to run `npx ts-node`. Apparently it’s because `npx` is a tool that now comes with npm that allows you to run binaries that are local to the project from the command line (or fetched remotely). It seem that running `ts-node` by itself is a global call, and since I don’t have it installed globally (and it looks like I shouldn’t) `npx` is the preferred approach.

</aside>

Second, I need to have an outline of how I’m going to run this ETL process. Here is my rough outline:

- [x]  Successfully read a sample CSV
- [x]  Successfully transform the sample CSV in any way
- [ ]  Successfully transform the CSV in a custom way (ie: change the header rows)
- [ ]  Successfully normalize sample CSV, (ie: there might be null values in the cells of the CSV that shouldn’t be there)
- [ ]  Successfully import a small test CSV through all previous steps and import them to Postgres
- [ ]  Successfully import a cleaned version of `features`, the smallest CSV of the actual data, into Postgres
- [ ]  Import the rest of the CSVs into Postgres

### Results Observed

Was able to complete 2 out of the three to-dos. Will continue tomorrow

[[GitHub - tsconfig/bases: Hosts TSConfigs to extend in a TypeScript app, tuned to a particular runtime environment](https://github.com/tsconfig/bases/)](https://github.com/tsconfig/bases/)

# 4/26 Day 3 **Overview**

## **Log**

### 1pm -Late start to the day, look into how to finish ETL process

### Challenge/Motivation

- [x]  Successfully transform the CSV in a custom way (ie: change the header rows)
- [ ]  Successfully normalize sample CSV, (ie: there might be null values in the cells of the CSV that shouldn’t be there)
- [ ]  Successfully import a small test CSV through all previous steps and import them to Postgres
- [ ]  Successfully import a cleaned version of `features`, the smallest CSV of the actual data, into Postgres
- [ ]  Import the rest of the CSVs into Postgres

### Actions Taken

Got pretty stuck figuring out how to use different csv parser packages, but in the end I ended up opting for simply using the Transform function within node streams to make my csv transformations.

<aside>
💡 I ended up not using the built in `Transform` class from within `node:stream` since `csv` had their own implementation of `Transform` within the package that extended the class and gave me more flexibility and ease of use. Additionally, because I used the `csv-parser` package to read and transform my headers from the csv directly on the first `pipe()` call, it converted it to JSON and then which I was able to convert back to JSON strings using the `transform` function in `csv`.

</aside>

### Results Observed

One of the biggest pains in the ass was getting the SQL format correct for creating a new table, I kept including a trailing comma it seems, and postgres was not happy with me because of it. 

# 4/27 Day 4 **Overview**

## **Log**

### 9am- I figured I should first try to copy over the csv files into postgres and see how that goes. From there I could then figure out how to normalize, etc.

### Challenge/Motivation

- [x]  Import csv from local to dockerized postgres instance
- [x]  Successfully normalize sample CSV, (ie: there might be null values in the cells of the CSV that shouldn’t be there)
- [x]  Successfully import a small test CSV through all previous steps and import them to Postgres
- [x]  Successfully import a cleaned version of `features`, the smallest CSV of the actual data, into Postgres
- [ ]  Import the rest of the CSVs into Postgres

### Actions Taken

Tried to copy over files from local machine to docker in order to have the referencable within my docker container. It took a bit, but finally was able to manage it by using the `docker cp <filename> <containerId>:<name>` but after that I kept getting errors that said:

```jsx
ERROR:  invalid input syntax for type integer: "2,1,Buttons,Brass"
CONTEXT:  COPY features, line 1, column id: "2,1,Buttons,Brass"
```

Because  the line “2,1,Buttons,Brass” was one big string vs individual strings, so I guess the error is correct. Next thing I’ll try is to manually change the csv and try this again.

Welp NEVERMIND ALL I NEEDED TO DO WAS ADD THE DELIMITER!

```jsx
\copy features FROM 'features.csv' DELIMITER ',';

```

### Results Observed

I realized that the features aren’t what I thought there were. My mental model was that the features had two properties, `Fabric` and `Canvas` but it’s actually `feature` `value` 

FINALLY WAS ABLE TO GET MY FEATURES CSV INTO POSTGRES!!!!!!!!!!!

This is why my CSV Parser looks like:

```jsx
import fs from 'node:fs';
import path from 'path';

import { transform } from 'csv';
import csv from 'csv-parser';

const readStream = fs.createReadStream(
  path.join(__dirname + '../../../data/features.csv')
);

const writeStream = fs.createWriteStream(
  path.join(__dirname + '../../../data/transformedFeatures.csv')
);

const transformer = transform((data) => {
  const stringifiedData: string[] = [];
  const jsonParsedData = [];
  const result = [];

  stringifiedData.push(JSON.stringify(data));

  for (let row of stringifiedData) {
    jsonParsedData.push(JSON.parse(row));
  }

  for (let featureObj of jsonParsedData) {
    let { id, product_id, feature, value, ...rest } = featureObj;
    if (value.includes(',')) {
      value = value.split(',').join('');
    }
    result.push(`${id}, ${product_id}, ${feature}, ${value}\n`);
  }

  return result.join('\n');
});

readStream
  .pipe(csv(['id', 'product_id', 'feature', 'value']))
  .pipe(transformer)
  .pipe(writeStream);
```

# 4/28 Day 5 **Overview**

## **Log**

### 9am- I was finally able to clean and upload the features csv into my postgres instance. Now it’s time to get the rest of the CSVs loaded in so that I can finally begin actually building out the API routes + queries.

### Challenge/Motivation

- [ ]  Create cleaner util functions for each CSV:
    - [x]  `styles`
    - [x]  `products`
    - [x]  `related`
    - [ ]  `photos`
- [ ]  Import the rest of the CSVs into Postgres
    - [x]  products
    - [x]  styles
    - [x]  related
    - [ ]  photos

### Actions Taken

So I was able to finish the CSV cleaner for products as well but kept on bumping on to an error:

```jsx
ERROR:  extra data after last expected column
```

Even though I knew I had mapped the exact number of header fields with data fields. I spent about 1-2 hours stuck on this problem and it was solved by adding `CSV` to my copy command. WHY? I DON’T KNOW when the previous command worked well for me

```jsx
\copy products FROM 'products.csv' DELIMITER ',' CSV;
```

Command to run my CSV cleaner functions:

```jsx
npx ts-node server/utils/stylesCleaner.ts
```

[["extra data after last expected column" while trying to import a csv file into postgresql](https://stackoverflow.com/questions/26701735/extra-data-after-last-expected-column-while-trying-to-import-a-csv-file-into-p)](https://stackoverflow.com/questions/26701735/extra-data-after-last-expected-column-while-trying-to-import-a-csv-file-into-p)

### Results Observed

I was able to successfully import my products csv, but I was required to use the TEXT option for the description instead of VARCHAR(255) cause the decription text was too long for varchar. 

**My ETL Process:**

1. Create a `cleaner` function to read, transform, and then write for each CSV. 
    1. I broke this down into smaller steps:
        1. Create a `testCSV.csv` with the first 10-30 rows of data from the original CSV.
        2. Create the table for the CSV entitiy, ie: products, features, etc.
        3. Run the cleaning function through the `testCSV.csv` and then produce a `clean_CSV.csv`
        4. Copy the `clean_CSV.csv` over to my docker container so that my PostgreSQL instance can have access to it by running:
            
            ```jsx
            docker cp /path/to/local/clean_csv.csv containerName:csvName.csv
            ```
            
        5. Once the CSV was loaded into the container and accessible by Postgres, I was able to copy over the CSV by running:
            
            ```jsx
            \copy table FROM 'clean_CSV.csv' DELIMITER ',' CSV;
            //the CSV option seems to depend, but i'll test to see if
            //i can use it all the time. For features didn't need it.
            //EDIT: used it with features so lets keep it as standard
            ```
            
        6. From here I would check to see if I got any errors such as `invalid syntax` or `data too long` or `extra data after last expected column`. Then I could go back and try to address this within my cleaning function.
        7. Once I fixed all errors I was able to read from the original CSV, not using `testCSV` and copy over the entire, now normalized, data set to Postgres.
2. Copy over `schema.sql` file from local to container:
    
    ```jsx
    docker cp /Users/davidroman/Documents/Coding/Projects/productsAPI/database/schema.sql productsapi-db-1:schema.sql
    ```
    
3. Run schema in Postgres:
    
    ```jsx
    psql -U db_user_name -d db_name -f schema.sql
    ```
    
4. Copy clean CSVs to container:
    
    ```jsx
    //products
    docker cp /Users/davidroman/Documents/Coding/Projects/productsAPI/data/clean_products.csv productsapi-db-1:products.csv
    
    //features
    docker cp /Users/davidroman/Documents/Coding/Projects/productsAPI/data/clean_features.csv productsapi-db-1:features.csv
    
    //photos
    docker cp /Users/davidroman/Documents/Coding/Projects/productsAPI/data/clean_photos.csv productsapi-db-1:photos.csv
    
    //related
    docker cp /Users/davidroman/Documents/Coding/Projects/productsAPI/data/clean_related.csv productsapi-db-1:related.csv
    
    //skus
    docker cp /Users/davidroman/Documents/Coding/Projects/productsAPI/data/clean_skus.csv productsapi-db-1:skus.csv
    
    //styles
    docker cp /Users/davidroman/Documents/Coding/Projects/productsAPI/data/clean_styles.csv productsapi-db-1:styles.csv
    ```
    
5. Copy CSVs into Postgres:
    
    ```json
    //products
    \copy products FROM 'products.csv' DELIMITER ',' CSV;
    
    //features
    \copy features FROM 'features.csv' DELIMITER ',' CSV;
    
    //related
    \copy related FROM 'related.csv' DELIMITER ',' CSV;
    
    //styles
    \copy styles FROM 'styles.csv' DELIMITER ',' CSV;
    
    //skus
    \copy skus FROM 'skus.csv' DELIMITER ',' CSV;
    
    //photos
    \copy photos (styles_id,url,thumbnail_url) FROM 'photos.csv' DELIMITER ',' CSV;\dt
    ```
    

# 5/10 Day 6 **Overview**

## **Log**

### 2pm- After taking a week off to move into my new apartment, let’s try to finish the rest of the CSV cleaning and building out the stub routes for the API

### Challenge/Motivation

- [x]  Create cleaner util functions for each CSV:
    - [x]  `photos`
- [x]  Import the rest of the CSVs into Postgres
    - [x]  photos

### Actions Taken

When I went to run my cleaning function on the photos, i got the following error:

```jsx
<--- JS stacktrace ---> FATAL ERROR: Ineffective mark-compacts near heap limit Allocation failed - JavaScript heap out of memory
```

So I looked around and found this helpful stackoverflow answer:

[[FATAL ERROR: Ineffective mark-compacts near heap limit Allocation failed - JavaScript heap out of memory in Ionic 3](https://stackoverflow.com/questions/53230823/fatal-error-ineffective-mark-compacts-near-heap-limit-allocation-failed-javas)](https://stackoverflow.com/questions/53230823/fatal-error-ineffective-mark-compacts-near-heap-limit-allocation-failed-javas)

Basically I needed to manually allocate more memory for node and ran the command suggested:

```jsx
export NODE_OPTIONS="--max-old-space-size=8192"
```

However, when I successfully ran the function, I noticed that I had less rows than the original CSV of 13,463,554. So I thought perhaps I ran out of memory again, but without an error this time. So I decided to allocate more memory and ran:

### Results Observed

I noticed that I ended up having fewer rows than the original, to be exact: 178 rows missing. After digging into it a bit more and getting an error from postgres when I tried to copy in the CSV, it seemed that something must be malformed in my CSV.

Lo and behold it was!

![Screenshot 2023-05-04 at 4.50.53 PM.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/2ad7effc-587e-496c-ab85-f7f4685fdb8d/Screenshot_2023-05-04_at_4.50.53_PM.png)

In lines 305 and 327, there was a weird break that I couldn’t figure out why. Turns out that the previous values were missing an ending `“`. 

However, I also noticed that the IDs within the CSV were inconsistent (ie not all sequential, jumping up from 5 to 10 or 1 and not all unique). Though there is not real way for me to truly know, I also suspect some duplicates as well. Regardless the way I ended up dealing with this was using the postgres table to auto assign sequential IDs and just import the rest of the columns like so:

```jsx
\copy photos (style_id,url,thumbnail_url) FROM 'photosTest.csv' DELIMITER ',' CSV;
```

Turns out that due to missing parentheses, it was corrupting the rest of my csv file at the time of trying to import it to postgres. So after spending 2 more days trying to figure out a way normalize the quotes in the CSV file, I decided to use the `node-csv` package in order to skip error causing lines and process the majority of rows that didn’t cause an error. What basically happened, is that because on line 49, there was a missing closing parenthesis, it chunked the rest of the rows into one data object with the rest of the keys holding the rest of the data. I just wasn’t able to figure out how to successfully parse out the rest of the rows and so I’ll just be skipping them so that it doesn’t corrupt the rest of my data. 

Ultimately I only lost 11 rows of data as I successfully imported 13,463,533 rows out of the original 13,463,544.

# 5/11 Day 7 **Overview**

## **Log**

### 9am- Start planning out what route and CRUD operations I’ll need for the API. However, also realize I need the SKUs CSV. So need to create the cleaner function and import it into Postgres.

### Challenge/Motivation

- [x]  Initialize API server
- [x]  Create cleaning function for `skus.csv`
- [x]  Import `skus.csv` to postgres
- [ ]  Define the routes expected by the API
    - Reference the [[API Documentation](http://mks.io/greenfield-api)](http://mks.io/greenfield-api)
    - Think of basic CRUD routes: Create, Read, Update, Delete
    - [x]  `GET products/list`-- get list of products
        
        Parameters
        
        | Parameter | Type | Description |
        | --- | --- | --- |
        | page | integer | Selects the page of results to return. Default 1. |
        | count | integer | Specifies how many results per page to return. Default 5. |
        
        Response: `Status: 200 OK`
        
        ```json
        [
          {
        		"id": 1,
        		"name": "Camo Onesie",
        		"slogan": "Blend in to your crowd",
        		"description": "The So Fatigues will wake you up and fit you in. This high energy camo will have you blending in to even the wildest surroundings.",
        		"category": "Jackets",
        		"default_price": "140"
        	},
          {
        		"id": 2,
        		"name": "Bright Future Sunglasses",
        		"slogan": "You've got to wear shades",
        		"description": "Where you're going you might not need roads, but you definitely need some shades. Give those baby blues a rest and let the future shine bright on these timeless lenses.",
        		"category": "Accessories",
        		"default_price": "69"
        	},
          {
        		"id": 3,
        		"name": "Morning Joggers",
        		"slogan": "Make yourself a morning person",
        		"description": "Whether you're a morning person or not. Whether you're gym bound or not. Everyone looks good in joggers.",
        		"category": "Pants",
        		"default_price": "40"
        	},
        	// ...
        ]
        ```
        

### Actions Taken

After I finally finished implementing my `skusCleaner` function and importing the clean data into Posgres, I was finally able to start stubbing out the API routes.

Basically, for my API design, I’m following a Layers architecture in order to divide concerns and responsibilities into different folders and files; allowing communication only between certain folders and files. I took inspiration from the following freeCodeCamp article:

[[The REST API Handbook – How to Build, Test, Consume, and Document REST APIs](https://www.freecodecamp.org/news/build-consume-and-document-a-rest-api)](https://www.freecodecamp.org/news/build-consume-and-document-a-rest-api)

My app will have 5 different layers, ordered in the following way:

![Screenshot 2023-05-11 at 12.18.39 PM.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/7ac4f783-f01e-428f-8d95-b64ebccf828a/Screenshot_2023-05-11_at_12.18.39_PM.png)

```tsx
//server/index.ts
import * as dotenv from 'dotenv';
dotenv.config();

import app from './server';

const PORT = process.env.PORT;

app.listen(PORT, () => {
  console.log(`listening on localhost:${PORT}`);
});
```

```tsx
//Application layer
//server/server.ts
import express, { Request, Response } from 'express';
import cors from 'cors';
import morgan from 'morgan';

import { connectToDatabase } from '../database';

const app = express();

/* Global middlewares */
app.use(cors());
app.use(morgan('dev'));
app.use(express.json());
app.use(express.urlencoded({ extended: true }));

app.get('/', async (req: Request, res: Response) => {
  try {
    connectToDatabase();
    res.json({ message: 'hello' });
  } catch (err) {
    console.error(err);
  }
});

export default app;
```

```tsx
//Routes Layer
//server/routes/router.ts
import { Router } from 'express';

import {
  listProducts,
  getProduct,
  getProductStyles,
  getRelatedProducts,
  createProduct,
  updateProduct,
  deleteProduct,
} from '../controllers';

const router = Router();

router.get('/products/list', listProducts);

router.get('/products/:product_id', getProduct);

router.get('/products/:product_id/styles', getProductStyles);

router.get('/products/:product_id/related', getRelatedProducts);

router.post('/products', createProduct);

router.put('/products/:product_id', updateProduct);

router.delete('/products/:product_id', deleteProduct);
```

```tsx
//Controllers Layer
//server/controller/index.ts
import { Request, Response } from 'express';
import {
  queryProductsList,
  queryProduct,
  queryProductStyles,
  queryRelatedProoducts,
  queryNewProduct,
  queryDeleteProduct,
} from '../models';

//GET All Products
export const getProductsList = async (req: Request, res: Response) => {
  const page = Number(req.query.page) || undefined;
  const count = Number(req.query.count) || undefined;

  try {
    const productsList = await queryProductsList(page, count);

    res.status(200).send(productsList);
  } catch (err) {
    res.status(500).send(err);
  }
};

//GET One Product
export const getOneProduct = async (req: Request, res: Response) => {
  const { product_id } = req.params;

  try {
    const product = await queryProduct(parseInt(product_id));

    res.status(200).send(product);
  } catch (err) {
    res.status(500).send(err);
  }
};

//GET Product Styles
export const getProductStyles = async (req: Request, res: Response) => {
  try {
  } catch (err) {
    res.status(500).send(err);
  }
};

//GET Related Products
export const getRelatedProducts = async (req: Request, res: Response) => {
  try {
  } catch (err) {
    res.status(500).send(err);
  }
};

//POST Create Product
export const createProduct = async (req: Request, res: Response) => {
  try {
  } catch (err) {
    res.status(500).send(err);
  }
};

//PUT Update Product
export const updateProduct = async (req: Request, res: Response) => {
  try {
  } catch (err) {
    res.status(500).send(err);
  }
};

//DELETE Product
export const deleteProduct = async (req: Request, res: Response) => {
  try {
  } catch (err) {
    res.status(500).send(err);
  }
};
```

```tsx
//Models Layer
//server/models/index.ts
import { Pool } from 'pg';

const pool = new Pool();

export const queryProductsList = async (page = 1, count = 5) => {
  try {
    const query = 'SELECT * FROM products ORDER BY id asc LIMIT $1 OFFSET $2;';
    const values = [count, page * count - count];

    const { rows } = await pool.query(query, values);

    return rows;
  } catch (err) {
    console.log('Error executing query', err);
  }
};

export const queryProduct = async (id: number) => {
  try {
    const query = 'SELECT * FROM products WHERE id=$1';
    const values = [id];

    const { rows } = await pool.query(query, values);

    return rows;
  } catch (err) {
    console.log('Error executing query', err);
  }
};

export const queryProductStyles = async () => {
  try {
  } catch (err) {
    console.log('Error executing query', err);
  }
};

export const queryRelatedProoducts = async () => {
  try {
  } catch (err) {
    console.log('Error executing query', err);
  }
};

export const queryNewProduct = async () => {
  try {
  } catch (err) {
    console.log('Error executing query', err);
  }
};

export const queryDeleteProduct = async () => {
  try {
  } catch (err) {
    console.log('Error executing query', err);
  }
};
```

### Results Observed

Once I had loaded all my data and started getting some results from Postman, I realized that I had extra whitespace from the data I was getting from my products queries, and I made changes in my cleaning function. So I decided to empty my database and reload all my data again by running:

```tsx
DROP SCHEMA public CASCADE;
CREATE SCHEMA public;
```

From there I ran my copying and loading command to Postgres and the whitespace was fixed!

Sample return when making a request to the `/products/list` endpoint.

![Screenshot 2023-05-11 at 4.42.04 PM.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/5c224ae8-91bf-4400-b6ec-f93987c0c20b/Screenshot_2023-05-11_at_4.42.04_PM.png)

As we can see the time it took was 250ms and less when using default params ~100ms, still far from our requirements, but this is a good start. 

Designing and building the API routes has been much more straightforward than trying to complete the ETL process has been for sure. The last thing I did today was almost finish the `queryProduct` function. I also made a change from using `Client()` to using `Pool()` given the suggestion of the docs that we should do this if we would be doing multiple queries. 

# 5/12 Day 8 **Overview**

## **Log**

### 9:30am- After stubbing out all of my API routes, controllers, and model functions, it’s time to finish them all up. However, I also plan on following a TDD approach for each function as well.

### Challenge/Motivation

- [ ]  Define the routes expected by the API
    - Reference the [[API Documentation](http://mks.io/greenfield-api)](http://mks.io/greenfield-api)
    - Think of basic CRUD routes: Create, Read, Update, Delete
    - [x]  `GET products/:product_id`-- get specified product
        
        Parameters:
        
        | Parameter | Type | Description |
        | --- | --- | --- |
        | product_id | integer | Required ID of the Product requested |
        
        Response: `Status: 200 OK`
        
        ```json
        {
        	"id": 11,
        	"name": "Air Minis 250",
        	"slogan": "Full court support",
        	"description": "This optimized air cushion pocket reduces impact but keeps a perfect balance underfoot.",
        	"category": "Basketball Shoes",
        	"default_price": "0",
        	"features": [
          	{
        			"feature": "Sole",
        			"value": "Rubber"
        		},
          	{
        			"feature": "Material",
        			"value": "FullControlSkin"
        		},
          	// ...
        	],
        }
        ```
        
    - [x]  `GET products/:product_id/styles`-- return all styles for given product
        
        Parameters:
        
        | Parameter | Type | Description |
        | --- | --- | --- |
        | product_id | integer | Required ID of the Product requested |
        
        Response: `Status: 200 OK`
        
        ```json
        {
        	"product_id": "1",
        	"results": [
          	{
        			"style_id": 1,
        			"name": "Forest Green & Black",
        			"original_price": "140",
        			"sale_price": "0",
        			"default?": 1,
        			"photos": [
          			{
        					"thumbnail_url": "urlplaceholder/style_1_photo_number_thumbnail.jpg",
        					"url": "urlplaceholder/style_1_photo_number.jpg"
        				},
          			{
        					"thumbnail_url": "urlplaceholder/style_1_photo_number_thumbnail.jpg",
        					"url": "urlplaceholder/style_1_photo_number.jpg"
        				}
          			// ...
        			],
        		"skus": {
        			"XS": 8,
        			"S": 16,
        			"M": 17,
        			"L": 10,
        			"XL": 15
        		}
        	},
          {
        		"style_id": 2,
        		"name": "Desert Brown & Tan",
        		"original_price": "140",
        		"sale_price": "0",
        		"default?": 0,
        		"photos": [
          			{
        					"thumbnail_url": "urlplaceholder/style_2_photo_number_thumbnail.jpg",
        					"url": "urlplaceholder/style_2_photo_number.jpg"
                }
              // ...
        			],
        		"skus": {
        			"S": 16,
        			"XS": 8,
        			"M": 17,
        			"L": 10,
        			"XL": 15,
        			"XXL": 6
        			}
        	},
          // ...
        }
        ```
        
    - [ ]  `GET products/:product_id/related`-- return id’s of products related to given product
        
        Parameters:
        
        | Parameter | Type | Description |
        | --- | --- | --- |
        | product_id | integer | Required ID of the Product requested |
        
        Response: `Status: 200 OK`
        
        ```json
        [
          2,
          3,
          8,
          7
        ],
        ```
        
    - [ ]  `POST products`--create new product
        
        Parameters:
        
        | Parameter | Type | Description |
        | --- | --- | --- |
        | product_id | integer | Required ID of the Product requested |
        
        Response: `Status: 201 Created`
        
    - [ ]  `PUT products/:product_id`-- update or replace a product given the ID
        
        Parameters
        
        | Parameter | Type | Description |
        | --- | --- | --- |
        | product_id | integer | Required ID of the Product requested |
        
        Response
        
        `Status: 200 OK`
        
    - [ ]  `DELETE products/:product_id`-- delete product with a given ID
        
        Parameters:
        
        | Parameter | Type | Description |
        | --- | --- | --- |
        | product_id | integer | Required ID of the Product requested |
        
        Response: `Status: 200 OK`
        
- [ ]  Integrate server and databases
    - [ ]  Define database queries
    - [ ]  Implement needed server logic
- [ ]  Write unit tests and integration tests to cover working service.
    - [ ]  Write unit tests to confirm your server side logic.
    - [ ]  Create integration tests to identify connection issues.
    - [ ]  *Consider using SuperTest*
- [ ]  Integrate front end with API (Maybe)
    - [ ]  Confirm that your new API successfully replaces all functionality of the legacy system.

### Action Taken

So once I had successfully created two model functions to query my database, I decided to take a stab at testing some of those queries using Jest, however, when it comes to testing databases, it seems a lot of people suggest mocking the database to test or using some test database, and from the looks of it my time priority my be better spent on doing other tests, maybe more focused on routes or continuing my queries and asking for Hugh’s help as I go along. For now I will continue on the development of my API. 

Another thing I needed to tackle was learning a bit of SQL to successfully do some joins in order to return the expected shape of my data. For example, my `products` table had everything need to return when queried by a product_id, except for the features array that needed to also be included. So I needed to perform a join to get all of the relevant data which ended up looking like this:

```tsx
//Read One Product
export const readProductById = async (
  id: number
): Promise<Product[] | null> => {
  try {
    const client = await pool.connect();
    const query =
      'SELECT products.*, features.feature, features.value FROM products INNER JOIN features ON products.id=$1 AND features.product_id=products.id';
    const values = [id];

    const { rows }: { rows: Product[] } = await pool.query(query, values);

    console.log('rows:', rows);

    client.release();
    return rows;
  } catch (err) {
    console.log('Error executing query', err);
    return null;
  }
};
```

However, this ended up returning my three product objects each with it’s own features, value key pair, where as I need it as one object with an array of features. So in order to do this business logic fix, I believe I need to it at the controller layer.

### Results Observed

WOW! So after changing my code from just connecting using `pool.query()` to instead manually grabbing a client by using `await pool.connect()` and then `pool.query()` follow by releasing the client: `client.release()`my queries have 10x reduced in time as you can see below. The average query time is now 25ms vs 250ms and up before. Really cool!

![Screenshot 2023-05-12 at 9.23.14 AM.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/e47e5054-eaea-488b-8c30-c09a81458b38/Screenshot_2023-05-12_at_9.23.14_AM.png)

`products/:product_id` using random client: 145ms

![Screenshot 2023-05-12 at 9.28.43 AM.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/57010d3a-fed3-4da0-8b94-49904c22c530/Screenshot_2023-05-12_at_9.28.43_AM.png)

`products/:product_id` using manual grabbing and releasing of client in pool: 78ms

![Screenshot 2023-05-12 at 9.30.32 AM.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/32b14319-dac3-4203-96fd-45c7ad639cd6/Screenshot_2023-05-12_at_9.30.32_AM.png)

A little background as to why I made the change from using `pg.Client()` to `pg.Pool()` from the docs: [https://node-postgres.com/apis/pool](https://node-postgres.com/apis/pool)

<aside>
💡 Do **not** use `pool.query` if you are using a transaction.

The pool will dispatch every query passed to pool.query on the first available idle client. Transactions within PostgreSQL are scoped to a single client and so dispatching individual queries within a single transaction across multiple, random clients will cause big problems in your app and not work. For more info please read [[transactions](https://node-postgres.com/features/transactions)](https://node-postgres.com/features/transactions) .

`pool.connect(callback: (err?: Error, client?: pg.Client, release?: releaseCallback) => void) => void`

Acquires a client from the pool.

- If there are idle clients in the pool one will be returned to the callback on `process.nextTick`.
- If the pool is not full but all current clients are checked out a new client will be created & returned to this callback.
- If the pool is 'full' and all clients are currently checked out will wait in a FIFO queue until a client becomes available by it being released back to the pool.
</aside>

<aside>
💡 Client instances returned from `pool.connect` will have a `release` method which will release them from the pool.

The `release` method on an acquired client returns it back to the pool. If you pass a truthy value in the `err` position to the callback, instead of releasing the client to the pool, the pool will be instructed to disconnect and destroy this client, leaving a space within itself for a new client.

You **must** release a client when you are finished with it.

If you forget to release the client then your application will quickly exhaust available, idle clients in the pool and all further calls to `pool.connect` will timeout with an error or hang indefinitely if you have `connectionTimeoutMillis` configured to 0.

</aside>

Making a request to `/products/1/styles` takes almost 4MINUTES!

![Screenshot 2023-05-12 at 1.58.17 PM.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/63e69300-237f-483e-a37b-9ed1d00302e7/Screenshot_2023-05-12_at_1.58.17_PM.png)

# 5/16 Day 9 **Overview**

## **Log**

### 9:30am- Next up will be in creating the rest of the routes and implementing the SQL queries.

### Challenge/Motivation

- [x]  `GET products/:product_id/related`-- return id’s of products related to given product
    
    Parameters:
    
    | Parameter | Type | Description |
    | --- | --- | --- |
    | product_id | integer | Required ID of the Product requested |
    
    Response: `Status: 200 OK`
    
    ```json
    [
      2,
      3,
      8,
      7
    ],
    ```
    
- [ ]  `POST products`--create new product
    
    Parameters:
    
    | Parameter | Type | Description |
    | --- | --- | --- |
    | name | string | Required ID of the Product requested |
    | slogan | string | Product Slogan |
    | description | string | Product Description |
    | category | string | Product Category |
    | default_price | number | Product Default Price |
    | features | Features[] | Product Features (feature, value) |
    
    Response: `Status: 201 Created`
    
- [ ]  `PUT products/:product_id`-- update or replace a product given the ID
    
    Parameters
    
    | Parameter | Type | Description |
    | --- | --- | --- |
    | product_id | integer | Required ID of the Product requested |
    
    Response
    
    `Status: 200 OK`
    
- [ ]  `DELETE products/:product_id`-- delete product with a given ID
    
    Parameters:
    
    | Parameter | Type | Description |
    | --- | --- | --- |
    | product_id | integer | Required ID of the Product requested |
    
    Response: `Status: 200 OK`
    
- [ ]  Integrate server and databases
    - [ ]  Define database queries
    - [ ]  Implement needed server logic
- [ ]  Optimize queries to read all under 50ms as baseline
- [ ]  Write unit tests and integration tests to cover working service.
    - [ ]  Write unit tests to confirm your server side logic.
    - [ ]  Create integration tests to identify connection issues.
    - [ ]  *Consider using SuperTest*
- [ ]  Integrate front end with API (Maybe)
    - [ ]  Confirm that your new API successfully replaces all functionality of the legacy system.

### Actions Taken

Having completed the first couple of queries and refactoring my instantiating of my client and releasing it according to the docs. I successfully was able to create a query for creating a new product and the related features in test tables. Next up will be making sure I can delete products as well. Once that’s done I’ll test it out using my real tables. 

### Results Observed

For the `GET /products/:product_id/related` I got ~90ms for the request

![Screenshot 2023-05-16 at 10.12.31 AM.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/ea490bce-474a-4016-bdb8-efe0e7011421/Screenshot_2023-05-16_at_10.12.31_AM.png)

# 5/17 Day 10 **Overview**

## **Log**

### 9:30am-

### Challenge/Motivation

- [x]  `POST products`--create new product
    
    Parameters:
    
    | Parameter | Type | Description |
    | --- | --- | --- |
    | name | string | Required ID of the Product requested |
    | slogan | string | Product Slogan |
    | description | string | Product Description |
    | category | string | Product Category |
    | default_price | number | Product Default Price |
    | features | Features[] | Product Features (feature, value) |
    
    Response: `Status: 201 Created`
    
- [ ]  `PUT products/:product_id`-- update or replace a product given the ID
    
    Parameters
    
    | Parameter | Type | Description |
    | --- | --- | --- |
    | product_id | integer | Required ID of the Product requested |
    
    Response
    
    `Status: 200 OK`
    
- [x]  `DELETE products/:product_id`-- delete product with a given ID
    
    Parameters:
    
    | Parameter | Type | Description |
    | --- | --- | --- |
    | product_id | integer | Required ID of the Product requested |
    
    Response: `Status: 200 OK`
    
- [ ]  Integrate server and databases
    - [ ]  Define database queries
    - [ ]  Implement needed server logic
- [ ]  Optimize queries to read all under 50ms as baseline
- [ ]  Write unit tests and integration tests to cover working service.
    - [ ]  Write unit tests to confirm your server side logic.
    - [ ]  Create integration tests to identify connection issues.
    - [ ]  *Consider using SuperTest*
- [ ]  Integrate front end with API (Maybe)
    - [ ]  Confirm that your new API successfully replaces all functionality of the legacy system.

### Actions Taken

Left off on completeing delete function

### Results Observed

`POST /products` ~145ms query

![Screenshot 2023-05-17 at 2.46.19 PM.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/8a9cbdaf-3ac1-4870-b5c2-10081de51360/Screenshot_2023-05-17_at_2.46.19_PM.png)

`DELETE /products/:product_id` ~2.76s

![Screenshot 2023-05-17 at 2.46.38 PM.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/24c63304-2086-4de3-9f72-6d2b28a3482c/Screenshot_2023-05-17_at_2.46.38_PM.png)