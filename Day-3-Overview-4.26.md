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