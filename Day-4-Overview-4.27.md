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