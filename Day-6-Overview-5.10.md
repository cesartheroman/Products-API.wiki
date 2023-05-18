# **Log**

## 2pm- After taking a week off to move into my new apartment, let’s try to finish the rest of the CSV cleaning and building out the stub routes for the API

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

<img width="1149" alt="Screenshot 2023-05-04 at 4 50 53 PM" src="https://github.com/cesartheroman/Products-API/assets/60380027/ff6a1a8d-0fab-4e96-bbb0-a0439f5d6e6c">

In lines 305 and 327, there was a weird break that I couldn’t figure out why. Turns out that the previous values were missing an ending `“`. 

However, I also noticed that the IDs within the CSV were inconsistent (ie not all sequential, jumping up from 5 to 10 or 1 and not all unique). Though there is not real way for me to truly know, I also suspect some duplicates as well. Regardless the way I ended up dealing with this was using the postgres table to auto assign sequential IDs and just import the rest of the columns like so:

```jsx
\copy photos (style_id,url,thumbnail_url) FROM 'photosTest.csv' DELIMITER ',' CSV;
```

Turns out that due to missing parentheses, it was corrupting the rest of my csv file at the time of trying to import it to postgres. So after spending 2 more days trying to figure out a way normalize the quotes in the CSV file, I decided to use the `node-csv` package in order to skip error causing lines and process the majority of rows that didn’t cause an error. What basically happened, is that because on line 49, there was a missing closing parenthesis, it chunked the rest of the rows into one data object with the rest of the keys holding the rest of the data. I just wasn’t able to figure out how to successfully parse out the rest of the rows and so I’ll just be skipping them so that it doesn’t corrupt the rest of my data. 

Ultimately I only lost 11 rows of data as I successfully imported 13,463,533 rows out of the original 13,463,544.