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

> Q. Why not use Openstreetmap?
> <br>A. Because the data we want to collect may be map-based, but not cartographic or appropriate for putting on a general-purpose map. Example: Rent prices

----

### Links:

<http://overpass-turbo.eu/s/qtM>
<br>Query on Overpass Turbo (Openstreetmap's data extractor) for "highway"="bus_stop" and "amenity"="bus_station" in Maharashtra.

<https://blog.mapbox.com/mapping-crowdsourced-locations-with-mapbox-and-google-docs-1e1c23abe2a2>
<br>Mapping Crowdsourced Locations with MapBox and Google Docs<br>
They made a custom web form to take a map location as input, and redirected it to google forms. The spreadsheet collecting the data publishes to web, which is picked up by the map and hence data is crowdsourced real-time.

<https://storymaps.arcgis.com/en/app-list/crowdsource/>
<br>Story Map Crowdsource by ESRI
<br>App for collecting map based data on topics of our choice. This seems geared towards collecting photos.
<br>\>\> Nope, we need a paid subscription for it.

<https://www.e-education.psu.edu/geog585/node/737>
<br>VGI (volunteered geographic information) and crowdsourced data collection<br>
Theory. No code. :<

<https://gis.stackexchange.com/a/19662/44746>
<br>Answer on stackexchange on using <https://opendata.socrata.com> , example of a map with a submission form.

<https://www.ushahidi.com>
<br>Ushahidi, a map-based crowdsourcing platform.

### Resources for custom web form submitting to google former
* Search "custom web form submit to a google form"
* <https://github.com/heaversm/google-custom-form>
* <https://wiki.base22.com/display/btg/Send+data+to+Google+docs+using+a+web+form+and+AJAX>
* <http://bionicteaching.com/custom-web-form-to-google-sheets/>