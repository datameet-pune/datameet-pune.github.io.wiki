![unpivot diagram](http://i.imgur.com/6nwUcKp.jpg)

### Check this out first
* <https://answerquest.github.io/table-unpivot/>
* <https://github.com/answerquest/table-unpivot>

### Problem statement
While the tool is almost accomplishing the task of unpivoting, there's a bug. It's sorting the entries in some way, not preserving the original sequence. Example:

```
1999.01.10,0 >> starting from 10th instead of 1st
1999.01.11,0
1999.01.12,0
1999.01.13,0
1999.01.14,0
1999.01.15,0
1999.01.16,0
1999.01.17,0
1999.01.18,0
1999.01.19,0
1999.01.20,0
1999.01.21,0
1999.01.22,0
1999.01.23,0
1999.01.24,0
1999.01.25,0
1999.01.26,0
1999.01.27,0
1999.01.28,0
1999.01.29,0
1999.01.30,0
1999.01.31,0
1999.01.01,0 >> 1st, 2nd etc start after last date of month
1999.01.02,0
1999.01.03,0
...
```

this is owing to the converted json being ordered in such a way. The JSON is created using a fork of a "Mr.Data Converter" tool. It interprets 10, 11, etc as numbers so puts them first, and 01, 02 etc as strings so puts them later. 

```
{
  "1999.01": {
    "10": 0, >> starting from 10th instead of 1st
    "11": 0,
    "12": 0,
    "13": 0,
    "14": 0,
    "15": 0,
    "16": 0,
    "17": 0,
    "18": 0,
    "19": 0,
    "20": 0,
    "21": 0,
    "22": 0,
    "23": 0,
    "24": 0,
    "25": 0,
    "26": 0,
    "27": 0,
    "28": 0,
    "29": 0,
    "30": 0,
    "31": 0,
    "01": 0, >> 1st, 2nd etc start after last date of month
    "02": 0,
    "03": 0,
...
```

But we want it to NOT do ANY ordering at all. The initial tabular data we started with.. the order must be maintained precisely in that way.
