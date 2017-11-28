# Project: Website for Crowdsourcing map based data

## Aim
To have a tool/platform using which we can collect (and share as we're collecting) map-based data for any topic.

## Front end
### Front end : viewing / extracting data
Check out **<https://overpass-turbo.eu/>**.

![overpass-purbo-screenshot](https://i.imgur.com/dm0CcNQ.png)

Same functionality as that of Overpass Turbo tool, ie..

* User runs a query using a tag or `key=value` combination or other such queries ([see examples here](http://wiki.openstreetmap.org/wiki/Tags))
* Is able to see result and extract the data in multiple forms just as Overpass Turbo does.

Difference from OSM : This website will not generate tilesets / slippy maps. It will simply make all the collected data available for bulk or custom extraction as Overpass Turbo does.


### Front end: contributing data
Here's where we differentiate from OSM. The website has different instances or topics created by its users, listed in the way open data portals are ([example](https://data.gov.in/)). 

1. User goes into a topic, for example "Government schools in Pune".
1. There a map shows the data collected so far. And there's statistics displayed. And further down the page, detailed blog-like listing of data points gathered.
1. User can place / drag a pin on the map to enter a new data point, enter relevant information and submit. 
1. "Relevant information" : this is where the need for this platform emerges. 
1. Some tags (`key=value` pairs) will be preset (or _hard-coded_) by the topic initiator. Example: `amenity=school`, `operator=Pune Municipal Corporation`. The contributor cannot edit these.
1. Then there are more tags like `name` (ie, key is `name` and value we fill) that are mandatory to fill. 
1. And then there are optional tags that the topic initiator has offered, for example `number_of_classrooms` and  the user may fill this or leave it empty. 
1. And THEN there are user-entered key-value pairs. User can enter more data, can add as many key-value pairs as needed in addition to the ones already decided. (see screenshot below)<br>![screenshot-tags in OSM](https://i.imgur.com/wcsx7vg.png)
1. There will be search-as-you-type auto-suggest for the new keys so that keys entered by other users for this topic are suggested first, followed by keys entered in the whole site.
1. As the data collects, the topic initiator will get to see the different tags entered or skipped by contributors, and could update which tags are preset, mandatory, optional and whether new tags should be allowed or not.
1. Reference: see [OSM wiki entry for school](https://wiki.openstreetmap.org/wiki/Tag:amenity%3Dschool) for suggested tags that can go with `amenity=school`. These pages could be loaded when the topic initiator is creating or editing the topic, to suggest associated tags for including.
1. Obviously the topic page also has an export link / section for exporting all the data gathered under this topic so far.
1. Image uploading also to be there. Explore possibility to hosting the uploaded images on imgur the way github or stackexchange does when we upload images when filing issues. [See here for clues](https://stackoverflow.com/search?q=upload+to+imgur+from+form). Alternately, take image URL and give instructions to users to upload on imgur or elsewhere and share link.
1. Import : the user can bulk-import existing data from OSM for that topic. The OSM id and versioning will have to be preserved to ensure re-integration into OSM in future (if we push the collected data to OSM, these points should not duplicate). Also, compatibility with the preset and mandatory key-value pairs will have to be addressed.
1. Bulk import : Enable submitting bulk data in CSV or other formats. This enables people that have already done some work on the topic to pool in their work.
1. A comments / discussion space is there for discussions to happen. specific data-points can be referred using shortcodes or so.

### Front end : Improving data
1. This could start as a derivative of the data collecting instance discussed in the previous section.
1. It could also be initiated from an import from OSM.
1. Over here, instead of contributing new places, existing data is shown and users can click to improve data points by filling in additional key-value pairs or editing existing key-value pairs.
1. Changes are tracked and can be reverted by topic owners and moderators: either for the whole topic or for a specific data point.
1. Discussion space would be present here as well.
1. The page links back to the data collector page in case the user decides some data needs to be added. Similarly, over there users will be given links to come here if they want to edit something and if this editing / improving instance exists for that topic.


## Backend
### Backend option 1 : Use Openstreetmap to collect this data.
**Pros**
* Existing database backend, so no need to develop our own.
* Could be done with little to no costs for server etc.

**Cons**
* the data we want to collect may be map-based, but not cartographic or appropriate for putting on a general-purpose map. Example: Rent prices, popular wada-pav stalls
* Since the data we'd want to collect can be raw, not thoroughly structured / referenced in nature, we wouldn't want to use a db where there is global moderator monitoring and things can get flagged and deleted beyond our control. We may want to push finalized data to OSM, but at collection stage it may be better to have a "safe space" so to say.

#### Backend option 2 : Use Mapbox API to collect this data
* See article: [The Datasets API is now available to all!](https://blog.mapbox.com/the-datasets-api-is-now-available-to-all-29942ac49015)
* See [Mapbox API Documentation](https://www.mapbox.com/api-documentation/#datasets)
* See this [discussion on Bangmandu.in repo](https://github.com/geohacker/bangmandu/issues/4)
* To figure out : Does using a public form to add data to the mapbox dataset entail unmasking the private accessToken and exposing it to the www? If yes, then would it be better to put the form in a users-only zone and recording the submitter's userid and possibly IP addr for back-tracing?

**Pros:** Same pros as OSM option, and..<br>
* It's our database and we don't have to fear sudden deletions by moderators from the other side of the planet.

**Cons:**
* Free account has limitations. It might be good for the pilot phase but if we go live then it gets into paid territory.

**Grace:**
* Mapbox has pay-as-you-go mode, which could be relied upon in initial days when we don't know how things will pan out.

#### Backend option 3 : Make own database
* DB structure has to be compatible with the extensible key-value pairs structure. Regular MySQL tables won't do.
* Need to figure out options for this. Have to find something that works on a server/config that doesn't cost the moon.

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
* <http://bangmandu.in/> - Running off github pages, this site live-updates location info. Mapbox API is used to gather live data. Figure out how this works, clone it. [See technical explanation here](https://github.com/geohacker/bangmandu/issues/4) (Update: figured out how to do it with client-side JS; accesstoken exposure concern is there)
* [Tree mapping campaign in Bengaluru by Gubbi Labs](https://gubbilabs.github.io/tree-map/index.html), uses mapbox api, [see script here](https://github.com/gubbilabs/tree-map/blob/gh-pages/build-satellite.js)
* Project open data: [site](https://project-open-data.cio.gov/) [schema](https://project-open-data.cio.gov/v1.1/schema/)

### Resources for custom web form submitting to google former
* Search "custom web form submit to a google form"
* <https://github.com/heaversm/google-custom-form>
* <https://wiki.base22.com/display/btg/Send+data+to+Google+docs+using+a+web+form+and+AJAX>
* <http://bionicteaching.com/custom-web-form-to-google-sheets/>

## Brainstorming: What kind of data might we gather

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
* citizen reporting sightings of animals, birds, plants, mushrooms etc
* prices of different items : food, FMCGs, hardware, services etc : tracking it over time
