![unpivot diagram](http://i.imgur.com/6nwUcKp.jpg)

### Check this out first
* <https://answerquest.github.io/table-unpivot/>
* <https://github.com/answerquest/table-unpivot>

### Problem statement
While the tool is almost accomplishing the task of unpivoting, there's a bug. It's sorting the entries in some way, not preserving the original sequence. Example:

Sample column structure:

xx | 01 | 02 | .. | 09 | 10 | 11 | ..
--|--|--|--|--|--|--|--
1999.01 | x | x | .. | x | x | x | ..

```
1999.01.10,0 >> starting from 10th instead of 1st
1999.01.11,0
1999.01.12,0
...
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
...
    "30": 0,
    "31": 0,
    "01": 0, >> 1st, 2nd etc start after last date of month
    "02": 0,
    "03": 0,
...
```

But we want it to NOT do ANY ordering at all. The initial tabular data we started with.. the order must be maintained precisely in that way.

