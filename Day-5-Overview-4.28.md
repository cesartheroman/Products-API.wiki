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
    \copy photos (styles_id,url,thumbnail_url) FROM 'photos.csv' DELIMITER ',' CSV;
    ```