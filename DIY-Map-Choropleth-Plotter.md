### Aim
A web page / app where people can upload map data and tabular data and link the two to plot a numberical column from the table on the map as choropleth.

> How it helps: It's not easy to get data into a shapefile. Better to keep them separate and use a script to load and plot the data onto the map.

### Concept Design
[![Design for DIY choropleth plotter](http://i.imgur.com/zdKfALzl.jpg)](http://i.imgur.com/zdKfALz.jpg)
<br>_click for seeing full image._

### More ideas
* If the map data is markers and not shapes, then figure out ways to plot that too. Then even map data can be CSV with lat/long columns.

### Evolution
<http://nikhilvj.cu.cc/files/wise-map.html><br>A Choropleth map script made by Nikhil that handles multiple sets of data and plots the selected one to a map of Pune's wards. Uses `papa.parse` to import CSV and array filter function to match shape with corresponding csv row. `.filter( function(data){return <shape.param> == <csv.param>; }); `

<https://bnamita.github.io/Village_Mapping_v2/> , repo: <https://github.com/bnamita/Village_Mapping_v2>
<br>Mapping village census data (by district) for Maharashtra
<br>By Namita B. With map data pre-determined, either census or custom CSV data can be plotted. What we want to do is the next step from this, where even map data can be made user-determined. Then the application can work for any geography.. cities, villages, talukas, districts, states, countries.