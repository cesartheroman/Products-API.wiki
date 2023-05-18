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