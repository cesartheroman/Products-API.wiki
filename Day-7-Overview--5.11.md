# Log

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

![Screenshot 2023-05-11 at 12 18 39 PM](https://github.com/cesartheroman/Products-API/assets/60380027/a48d1e71-1959-47f9-9ee2-81f0cf09b5b3)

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

![Screenshot 2023-05-11 at 4 42 04 PM](https://github.com/cesartheroman/Products-API/assets/60380027/e9fdc7be-0f35-485e-a426-eee72c7f77f7)

As we can see the time it took was 250ms and less when using default params ~100ms, still far from our requirements, but this is a good start. 

Designing and building the API routes has been much more straightforward than trying to complete the ETL process has been for sure. The last thing I did today was almost finish the `queryProduct` function. I also made a change from using `Client()` to using `Pool()` given the suggestion of the docs that we should do this if we would be doing multiple queries. 