<< back to [DataMeet Pune](https://datameet-pune.github.io/) home page

## Aim of this project:
To arrive at a database of bus stops used by PMPML bus service, which is unique (one entry per stop, no repetitions and having a UID) and geo-located (every stop has a latitude and longitude value).

## Skills needed : 
* GIS or R based computing; or QGIS basic usage with plenty of time.
* exporting data from excel to a csv
* using OpenRefine
* sorting, manipulating tabular data
* quickly mapping any number of selected tabular data entries for spot checking; potentially creating a tool to get that done.

## Project Status
Step 5 is complete; step 6 onwards to do. Project is **OPEN** to join in.

## Team
Lead: Nikhil VJ, nikhil.js (at) gmail.com, +919665831250

## Steps
### 1] Starting dataset:
Pune Open Data portal has released route mapping database in Jan 2017 

[BRT & Non BRT Route Details & Bus Stop LatLong.xls](http://opendata.punecorporation.org/Citizen/CitizenDatasets/Index?categoryId=15&dsId=112&search=bus)

(readers new to this: you will have to download and open up this file to understand what’s written next)

_Note: there are two other files that have only one sheet’s worth of the same data, so leaving them out. But here are the links to them: [en](http://opendata.punecorporation.org/Citizen/CitizenDatasets/Index?categoryId=15&dsId=56&search=route), [mr](http://opendata.punecorporation.org/Citizen/CitizenDatasets/Index?categoryId=15&dsId=57&search=route)_

### 2] Combining the "376.." and "short.." sheets into one :

[All routes.csv](http://nikhilvj.cu.cc/wp-content/uploads/2017/04/All-routes.csv)

Watch out for : duplications

The all-routes listing has both brts and non-brts stops, coded as per route number and sequence, in a non-unique way. Totally 35k+ entries.

### 3] BRTS stops :
We have a unique listing, with lat-long info.

[brts unique stops.csv](http://nikhilvj.cu.cc/wp-content/uploads/2017/04/brts-unique-stops.csv)

To do: Create a unique id column and assign a UID to each distinct stop.

_Nikhil: Recommending a coding convention we had arrived at earlier : 6 chars, first 5 chars being an acronym of the stop such that a reader can make out which stop it is; and then last char being a serial number in case there are multiple stops at that location.<br>
example: for Swargate: SWRGT1, SWRGT2 etc.<br>
... this said, feel free to explore and arrive at your own coding convention. I'll recommend to not have just random numbering, rather have some way of coding in the general name of the stop so that when someone is reading these codes they can reasonably identify them. It makes debugging a lot easier._

### 4] Non-BRTS stops:
We have a unique names list, but without lat-long info.

### 5] Clustering by stop names:

When we plot a Venn diagram on the stop names list in brts, non-brts and all-listings (ie, 3 circles), we get varying numbers with english names and marathi names. This indicates that there may be variations in spellings in the data.

Recommendation from Nikhil: We can use a tool called[OpenRefine](http://openrefine.org/) to find and normalize varying spellings. It finds all entries having slightly varying letters, and allows the user to change all entries to just one spelling. One way to go about this: adding new columns (en and mr) for normalized names. After a round through OpenRefine we see what we have and take a call if we should proceed with normalized names. I’ll volunteer to do this and post the resulting files and one or more screenshots of the process here.  

#### 19.04.17:

1. Combined all the data (brts stops, non-brts stops and all routes listing) into one spreadsheet (csv). 
2. Duplicated the stop name columns to “Name-en-normalized” and “Name-mr-normalized” (worked only on former for now)
3. Loaded it on OpenRefine. 
4. Used Text facet &gt; Clustering on the “Name-en-normalized” column (clone of Stop Name)  
5. Clustered together the entries with similar names, and through the Merge action, “normalized” them. ie, chose one name and assigned it to all the cells in the cluster. [See screenshot](http://nikhilvj.cu.cc/files/pmpml/openrefine%20stops%20cluster%20screenshot.png). 
6. There were many modes of clustering available.. tried them all. 
7. Did this process with English names only for now. 
8. The output data file is here: [bus-combined-en-normalized.csv](http://nikhilvj.cu.cc/files/pmpml/bus-combined-en-normalized.csv) ([zip](http://nikhilvj.cu.cc/files/pmpml/bus-combined-en-normalized.csv.zip)) 
9. You can run a diff check on the stop names and ~normalized~ columns to see which entries are changed. 
10. After normalizing, the venn diagram comes like this: 
12. Inference: 96.4% of 2320 unique stop names given in the all-routes listing are referenced in BRT or nonBRT unique stop listings. Prior to normalization this figure was 94.7% of 2396 names. With some manual inspection and lat-long lookup, it may be possible to reconcile the outlier entries too. 
13. Separated the data into the three respective lists again: [all routes-en-normalized.csv](http://nikhilvj.cu.cc/files/pmpml/all%20routes-en-normalized.csv) , [brts-stops-en-normalized.csv](http://nikhilvj.cu.cc/files/pmpml/brts-stops-en-normalized.csv), [nonbrts-stops-en-normalized.csv](http://nikhilvj.cu.cc/files/pmpml/nonbrts-stops-en-normalized.csv) . (get [zip](http://nikhilvj.cu.cc/files/pmpml/refined.zip) of all 3) 
14. These files can be used for next steps.

### 6] Geo-spatial clustering

At the meetup on 15/4/17 we did a manual run of zooming in on a street and clustering stops that were very close to each other. We then saw the attributes and found them to have two distinct names. This sort of clustering could be automated and then we can go through the clusters manually.

### 7] Manual Clustering and UID, Lat-long assigning

Once clustering by name and by location is done, now the clusters need to reviewed manually, to catch any mistakes etc. And with this, three new columns need to be created: UID, new-latitude, new-longitude. Now, to take an example, all entries for SP College bus stop (ie, one cluster) are to be given one UID, and the best lat-long pair from the multiple entries (or find the stop's actual lat-long location).
<br> Note: Do not delete the repeating entries; do not delete any of the existing columns. We need these to link-back when creating the routes database.

### 8] Structuring the data to match _stops.txt_ of static GTFS

* Download a copy of this ["template for gtfs conversion" spreadsheet](https://docs.google.com/spreadsheets/d/1JL5ClgiB1VFY54hg8KTkQm0T_8xfNUwK1y4RnMWnXcg/edit?usp=sharing).
* See the **stops.txt** worksheet here.
* See the [static GTFS reference page](https://developers.google.com/transit/gtfs/reference/stops-file) for more details on stops.txt. The _parent_station_ specification might come of use.
* Fit the data accordingly. This is the output of this project.

## Other
Old doc: [Project working log : Pmpml bus stops](https://docs.google.com/document/d/12hRma83L1eHpVM7LV-e9MKhnbbCzpEJe5YISKs5eJmY/edit?usp=sharing)

