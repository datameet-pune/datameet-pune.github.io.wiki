![MH Villages on QGIS](http://i.imgur.com/3OtFE8H.jpg)

* [Write-up on the project](https://craigdsouza.github.io/village_mapping/) created by Craig
* [Tracking sheet](http://tinyurl.com/dmpune17916) for the metadata in this shapefile

### Processing shapefile for use in web interface
* Challenge: With many shapes with repeating village codes of 2011 census, the original shapefile we had could not be used in web-based programs. As it needs at least one column/field with unique and non-blank values. 
* Also, there were several blanks (shapes without any 2011 census code assigned) and it might be better to serialize them and have a way to track them too.
* Therefore we decided to copy the 2011 codes to a new field/column, NEWCD2011, and there rename the repeating village codes by suffix R01, R02 etc. And the blanks were assigned numbers followed by district code. eg: B001D497 , B002D497 , B003D497. Full log of this process is linked below.
* [Log of processing shapefile for web interface](https://docs.google.com/document/d/1JzdHpGpuNBqad717gLa2M2hQ1rMMLLv6FWdxw6-b9Cs/edit?usp=sharing)
* [Download the MH Villages v2W2 shapefile](https://drive.google.com/open?id=0B3gxOiUzXTR-RVdZNXh4X1huUG8) (output of above)

[<img align="right" src="https://raw.githubusercontent.com/datameet-pune/datameet-pune.github.io/master/images/punedistchoro.jpg" alt="" width="300" height="261" />](https://raw.githubusercontent.com/datameet-pune/datameet-pune.github.io/master/images/punedistchoro.jpg)
### Web interface
* [Choropleth visualization of census data for MH villages](https://bnamita.github.io/Village_Mapping_v2/) created by Namita B :: [project on github](https://github.com/bnamita/Village_Mapping_v2/tree/master)
* [upload-your-own-csv version](https://github.com/bnamita/Village_Mapping_v2/tree/Upload-own-csv)

### Project: Improving the Shapefile
Taking Census data as the benchmark, we can compare the shapefile data with it and locate discrepancies.

![venn overlap](http://i.imgur.com/jUIkVqB.jpg)

400 villages in census data don't have a corresponding shape, and 616 shapes in shapefile don't have a matching census entry. We can separate out this data and attempt to reconcile it.

### Version numbers explanation
* v1: First dump we received of MH Villages shapefile. This had only 2001 census codes; and did not have 2011 census codes nor did it have the names of the villages.
* v2: Second dump of MH Villages shapefile with 2001, 2011 census codes and village names too. So we decided to work with this.
* v2.2 (deprecated): This was an attempt to get around the challenge of repeating village codes and blanks through QGIS's dissolve function. But it distorted the whole shapefile too much, so we abandoned this one.
* v2W1: made for use in web interface. New columns added to have a unique, non-blank field for indexing. Also, some initially detected obvious errors were fixed (tracked in tracking sheet)
* v2W2: Optimized v2W1 to smaller size by using the simplify feature on mapshaper.org. (zipped shapefile is 32mb; was 122mb earlier)

### Related projects
* [IndiaWikiFiles](https://github.com/IndiaWikiFiles/Maharashtra) : Wiki files for villages and towns in Maharashtra based on Census 2011 (the project has work going on for other states too)
* [indian_village_directory](https://github.com/gggodhwani/indian_village_directory) : List of villages in India with census codes from 2011, programmatically scraped from <http://lgdirectory.gov.in/>

### Links
* <http://www.mrsac.gov.in> MRSAC : Maharashtra Remote Sensing Applications Centre
* [MRSAC Geo-referencing of Village Map Project (GVMP)](http://mrsac.gov.in/en/projects/high-resolution-data-base-mapping/geo-referencing-village-map-project-gvmp) : this is probably where the MH Villages shapefile has come from.
* [MRSAC: Taluka maps](http://www.mrsac.gov.in/en/taluka-maps) : PDFs of talukas, with the village boundaries and names. These can be taken as official/benchmark source to compare the MH Villages shapefile's village and taluka boundaries with, and to detect missing villages, clarify boundaries etc.
* <http://lgdirectory.gov.in/> : Local Government Directory : facilitates State Departments to update the directory with newly formed panchayats/local bodies,re-organization in panchayats, conversion from Rural to Urban area etc and provide the same info in public domain.
* GSDA (Groundwater Surveys & Development Agency) website: PDF maps of all villages in Maharashtra with water harvesting zones marked <https://gsda.maharashtra.gov.in/gwrechargemap.html>

### More datasets
* <https://github.com/justinelliotmeyers?utf8=%E2%9C%93&tab=repositories&q=india&type=&language=> Multiple datasets here, it would be worth to compare all the different datasets we have.
