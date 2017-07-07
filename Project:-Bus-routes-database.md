# Project note : PMPML Routes

Skills needed : working with excel/spreadsheets, sorting/filtering, doing comparisons between lists (which can be done through R or an simpler online tool like Venny)

1] Go on pune [open data portal](http://opendata.punecorporation.org/Citizen/User), and download these datasets : &quot;BRT &amp; Non BRT Route Details &amp; Bus Stop LatLong&quot;, &quot;Route wise Time Table of PMPML Buses&quot;, &quot;route mapping&quot;

2] Between them, the datasets provide the following:

1. Routes listing, with unique id

2. Sequence of stops in each route

3. Timetables

3] I (Nikhil) have prepared a &quot;template for gtfs conversion&quot; spreadsheet here:

[https://docs.google.com/spreadsheets/d/1JL5ClgiB1VFY54hg8KTkQm0T\_8xfNUwK1y4RnMWnXcg/edit?usp=sharing](https://docs.google.com/spreadsheets/d/1JL5ClgiB1VFY54hg8KTkQm0T_8xfNUwK1y4RnMWnXcg/edit?usp=sharing)

Download a copy and open it up; delete the existing dummy data rows.

4] Figure/sort out, clean and put the data from the pmpml datasets into the  &quot;routes-db&quot; and &quot;sequence-db&quot; sheets in the template. Note that this will involve some brainstorming and decision-making and isn&#39;t a straightforward copy-paste job.

5] Once this and the work on [bus stops](https://docs.google.com/document/d/12hRma83L1eHpVM7LV-e9MKhnbbCzpEJe5YISKs5eJmY/edit?usp=sharing) is done, we&#39;ll have a database that is machine-readable and ready for creating [static GTFS feed](https://github.com/google/transit/blob/master/gtfs/spec/en/reference.md) for PMPML.

6] Bigger Picture:

This task / project ties in to a long term process of improving PMPML through increased transparency and systemization. The global standard data format for public transit is (GTFS), which is used by Google Transit and most transit related apps. It critically needs a stop-centric database and routes laid out in a systemized way. We want to achieve this critical dataset in an open sourced manner, such that there is no private ownership or secrecy and the database is openly and freely available to all persons and groups who are working on improving PMPML.

