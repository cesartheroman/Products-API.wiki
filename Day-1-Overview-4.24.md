## **Log**
Today was the first day of the project. I spent the morning reviewing expectations and diving into my work...

### 11:00am - Designed Schema/looked at CSVs

### Challenge/Motivation

Given the challenge of rebuilding the API for the project, I started by identifying what data needed to be stored. From there, I worked to design how this could fit within my RDBMS.

Opening up the CSV files proved to be a challenge in and of itself, given that we’re talking about a combined amount of ~4.7GBS worth of memory in order to open all the files. I opened each one individually and took screenshots of them to later reference. 

************************Features CSV: 2,218,658 rows —fastest to open? 20.6sec************************

<img width="387" alt="Screenshot 2023-04-24 at 12 10 09 PM" src="https://github.com/cesartheroman/Products-API/assets/60380027/f9d590e1-7392-4811-b6c3-da4d541f1939">

************Products CSV: 1,000,012 rows************

<img width="2125" alt="Screenshot 2023-04-24 at 11 43 08 AM" src="https://github.com/cesartheroman/Products-API/assets/60380027/93061293-bdc6-4769-88a4-f1f454a53e45">

**************Photos CSV: 13,463,544 rows**************

<img width="2497" alt="Screenshot 2023-04-24 at 12 05 16 PM" src="https://github.com/cesartheroman/Products-API/assets/60380027/dacad5f1-3e1f-40e1-9238-97dfa17432b9">

**********************Styles CSV: 1,048,577 rows 20.99sec**********************

<img width="535" alt="Screenshot 2023-04-24 at 12 37 30 PM" src="https://github.com/cesartheroman/Products-API/assets/60380027/8c91afa6-7dd7-47ce-af78-11e7d646cd02">

******************Related CSV: 4,510,018 rows******************

<img width="309" alt="Screenshot 2023-04-24 at 12 38 44 PM" src="https://github.com/cesartheroman/Products-API/assets/60380027/844fd7e3-066e-4adc-a77f-e454b09c06b3">

**SKUS CSV: 26,961,740 Rows**

<img width="191" alt="Screenshot 2023-05-11 at 10 42 53 AM" src="https://github.com/cesartheroman/Products-API/assets/60380027/8aff6568-487e-4429-bbfc-288d5d2cc62b">

Once I had been able to check out each CSV and start finding out each’s relation to their other tables I was able to create an initial diagram of my data models. 

********Initial take aways:********

- I noticed that none of the CSVs followed a consistent header naming pattern. IE: Features had 2 header columns that started with the number 1, and Fabric and Canvas were both capitalized
- styles had more consistency but productId didn’t follow the text_text pattern the other column headers had
- Photos had a similar problem with styleId
- Products was more uniform
- malformed data that I couldn't even being to identify because of not having the ability to fully open the CSVs

Knowing this, I’m going to have to do a couple of things:

- Normalize the CSVs somehow. Meaning running some sort of ETL process so that my headers and columns are all matching
- After normalizing the data,  I can go ahead and import it to my PostgreSQL DB

### Actions Taken

I designed a schema with 6 tables to hold the needed data. The schema I decided on ended up being this:

<img width="833" alt="Screenshot 2023-05-17 at 4 43 36 PM" src="https://github.com/cesartheroman/Products-API/assets/60380027/d0ee0ff2-49c8-445a-8b4a-14639af5a52b">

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