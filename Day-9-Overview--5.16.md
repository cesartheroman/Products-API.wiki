# Log

## 9:30am- Next up will be in creating the rest of the routes and implementing the SQL queries.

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

![Screenshot 2023-05-16 at 10 12 31 AM](https://github.com/cesartheroman/Products-API/assets/60380027/1fe37750-3592-4dbe-afdd-61a0427ac0df)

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

Was able to finish my delete function and create. Left is the update function

### Results Observed

`POST /products` ~145ms query

![Screenshot 2023-05-17 at 2 46 19 PM](https://github.com/cesartheroman/Products-API/assets/60380027/1313a909-a1ca-409a-ad1d-e806530d996f)

`DELETE /products/:product_id` ~2.76s

![Screenshot 2023-05-17 at 2 46 38 PM](https://github.com/cesartheroman/Products-API/assets/60380027/256b8710-e6e4-483b-9ac7-568fe149f829)
