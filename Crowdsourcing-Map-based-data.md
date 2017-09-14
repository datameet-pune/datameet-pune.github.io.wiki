### What kind of data might we gather

Brainstorming:

* groundwater data
* urban farms
* ranwater harvesting
* solar water heater usage
* composting
* waste segregation
* industries / factories
* govt offices
* rent, prices of housing and shops
* create a base layer of societies and residential buildings in Pune, onto which other data like waste segregation status, RWH etc can be put
* prices of different items : food, FMCGs, hardware, services etc : tracking it over time

## Project: Tool for Crowdsourcing map based data

### Aim
To have a tool/platform using which we can collect (and share as we're collecting) map-based data for any topic.

### Front end : viewing / extracting data
Check out **<https://overpass-turbo.eu/>**.

![overpass-purbo-screenshot](https://i.imgur.com/dm0CcNQ.png)

Same functionality as that of Overpass Turbo tool, ie..

* User runs a query using `key=value` combination or other such queries ([see examples here](http://wiki.openstreetmap.org/wiki/Overpass_API/Overpass_API_by_Example))
* Is able to see result and extract the data in multiple forms just as Overpass Turbo does.

### Front end: contributing data
<to be done>

### Backend option 1 : Use Openstreetmap to collect this data.
**Pros**
* Existing database backend, so no need to develop our own.
* Could be done with little to no costs for server etc.

**Cons**
* the data we want to collect may be map-based, but not cartographic or appropriate for putting on a general-purpose map. Example: Rent prices, popular wada-pav stalls
* Since the data we'd want to collect can be raw, not thoroughly structured / referenced in nature, we wouldn't want to use a db where there is global moderator monitoring and things can get flagged and deleted beyond our control. We may want to push finalized data to OSM, but at collection stage it may be better to have a "safe space" so to say.


----

### Links:

* <http://overpass-turbo.eu/s/qtM> : Query on Overpass Turbo (Openstreetmap's data extractor) for "highway"="bus_stop" and "amenity"="bus_station" in Maharashtra.
* [Mapping Crowdsourced Locations with MapBox and Google Docs](https://blog.mapbox.com/mapping-crowdsourced-locations-with-mapbox-and-google-docs-1e1c23abe2a2) : They made a custom web form to take a map location as input, and redirected it to google forms. The spreadsheet collecting the data publishes to web, which is picked up by the map and hence data is crowdsourced real-time.
* [Story Map Crowdsource by ESRI](https://storymaps.arcgis.com/en/app-list/crowdsource/) : App for collecting map based data on topics of our choice. This seems geared towards collecting photos. Nope, we need a paid subscription for it.
* [VGI (volunteered geographic information) and crowdsourced data collection](https://www.e-education.psu.edu/geog585/node/737): Theory. No code. :<
* <https://gis.stackexchange.com/a/19662/44746> : Answer on stackexchange on using <https://opendata.socrata.com> , example of a map with a submission form.
* <https://www.ushahidi.com> : Ushahidi, a map-based crowdsourcing platform.
* Conversation on DataMeet mailing list about [Consolidating different kinds of data](https://groups.google.com/forum/#!searchin/datameet/rainfall$20data|sort:relevance/datameet/0HP-coeHpCA/-M8lD2sq6WkJ)
* Conversation on DataMeet mailing list about [Met Data Archive for India - Proposal for a Data Portal](https://groups.google.com/forum/#!searchin/datameet/rainfall$20data%7Csort:relevance/datameet/aBNIqLjrIWM/dG73Q3h5CwAJ)
* <http://bangmandu.in/> - Running off github pages, this site live-updates location info. Mapbox API is used to gather live data. Figure out how this works, clone it.

### Resources for custom web form submitting to google former
* Search "custom web form submit to a google form"
* <https://github.com/heaversm/google-custom-form>
* <https://wiki.base22.com/display/btg/Send+data+to+Google+docs+using+a+web+form+and+AJAX>
* <http://bionicteaching.com/custom-web-form-to-google-sheets/>