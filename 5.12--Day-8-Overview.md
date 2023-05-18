# Log

## 9:30am- After stubbing out all of my API routes, controllers, and model functions, it’s time to finish them all up. However, I also plan on following a TDD approach for each function as well.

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

![Screenshot 2023-05-12 at 9 23 14 AM](https://github.com/cesartheroman/Products-API/assets/60380027/9f9d37b4-83d7-4fd1-8c6b-2f0379ad5c30)

`products/:product_id` using random client: 145ms

![Screenshot 2023-05-12 at 9 28 43 AM](https://github.com/cesartheroman/Products-API/assets/60380027/28457aff-86bb-4550-8a58-ec303842b67a)

`products/:product_id` using manual grabbing and releasing of client in pool: 78ms

![Screenshot 2023-05-12 at 9 30 32 AM](https://github.com/cesartheroman/Products-API/assets/60380027/3d6d74db-94ba-4af4-9d02-5f67bb4fc664)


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

![Screenshot 2023-05-12 at 1 58 17 PM](https://github.com/cesartheroman/Products-API/assets/60380027/42b4747b-ed46-49de-be0e-d544475585ea)