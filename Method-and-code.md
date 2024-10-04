A custom Python environment in which to run the gtfs_functions script was created – ‘gtfsanalysis’. This was to enable an older version of Python 3.8 to run that is compatible with the script and necessary dependencies. 

First the Python package was installed and package imported using the code below:
</p>
<blockquote lang="en-US" class="western">pip install gtfs_functions</blockquote>
<blockquote lang="en-US" class="western">python 
</blockquote>
<blockquote lang="en-US" class="western">from gtfs_functions import
Feed</blockquote>
<p lang="en-US" class="western">Then the GTFS file was imported using
the code below:</p>
<blockquote lang="en-US" class="western">gtfs_path =
‘data/1/google_transit.zip’</blockquote>
<p lang="en-US" class="western">The following code was then used to
define time windows as specified above in Table 5:</p>
<blockquote lang="en-US" class="western">time_windows = [0, 7, 9, 16,
18, 22, 24]</blockquote>
<blockquote lang="en-US" class="western">or</blockquote>
<blockquote lang="en-US" class="western">time_windows = [0, 9, 19,
24]</blockquote>
<p lang="en-US" class="western">This was then used to return stop
frequencies within a specific date range by the specified time
windows:</p>
<blockquote lang="en-US" class="western">feed = Feed(gtfs_path,
start_date='2023-12-28', end_date='2023-12-28',
time_windows=time_windows)</blockquote>
<blockquote lang="en-US" class="western">stop_freq = feed.stops_freq</blockquote>
<p lang="en-US" class="western">As both weekend and weekday buckets
cannot be included in the same script, this process had to be
repeated twice for each GTFS file.</p>
<p lang="en-US" class="western">Results were exported from Python as
a GeoJSON file using the Geopandas module and the following code:</p>
<blockquote lang="en-US" class="western">stop_freq.to_file('stops_freq_&lt;day_type&gt;_&lt;GTFS
file number&gt;_&lt;working name&gt;.geojson', driver='GeoJSON')</blockquote>
<p lang="en-US" class="western">This was repeated for all relevant
GTFS files provided by DTP. Each .zip file contains a separate
transport mode, shown in Table 6 below.</p>
<p lang="en-US" style="line-height: 100%; margin-bottom: 0.11cm"><a name="ZOTERO_BREF_9ew0qSxBFNoT"></a>
<font size="2" style="font-size: 10pt"><b>Table 6: Organisation of
Victorian GTFS files <span lang="en-AU">(Victorian Department of
Transport &amp; Planning 2023)</span></b></font></p>

File number | Mode(s) included | Included in analysis?
-- | -- | --
1 | Regional V/Line rail 			services | Yes 			(part)
2 | Metropolitan rail services | Yes
3 | Metropolitan tram services | Yes
4 | Metropolitan 			bus services | Yes
5 | Regional V/Line coach 			services | No
6 | Regional 			town bus services | No
7 | Flexiride | No
8 | Night 			Bus | No
9 | (Not 			used) | No
10 | Interstate | No
11 | SkyBus | No


<p lang="en-US" class="western">Once public transport stops for each
of the four categories with a high frequency service were identified,
these were loaded into QGIS as points in four separate files – one
each for regional train, metropolitan train, tram and bus. Note that
regional train services were clipped to the Greater Melbourne
boundary.</p>
<p lang="en-US" class="western">The working QGIS file was reprojected
to VicGrid GDA 2020 (EPSG:7899) for consistency, ease of use and to
coordinate units of measurement.</p>
<p lang="en-US" class="western">All data points were loaded into QGIS
as separate files by mode, day and time bucket.</p>
<p lang="en-US" class="western">Stops and stations with
‘turn-up-and-go’ service was extracted by using the frequency=*
field and window=* to filter. This was done using the following
formula:</p>
<blockquote lang="en-US" class="western">‘window&quot; =
'9:00-16:00' 
</blockquote>
<blockquote lang="en-US" class="western">AND &quot;mins_per_trip&quot;
&lt;= 10</blockquote>
<p lang="en-US" class="western">For metropolitan rail, additional
filters were used to exclude Hallam and Berwick Railway Stations to
account for disruptions at the time:</p>
<blockquote lang="en-US" class="western">&quot;window&quot;  =
'9:00-19:00'</blockquote>
<blockquote lang="en-US" class="western">AND &quot;min_per_trip&quot;
&lt;= 10</blockquote>
<blockquote lang="en-US" class="western">AND &quot;stop_name&quot; !=
'Hallam Railway Station (Hallam)'</blockquote>
<blockquote lang="en-US" class="western">AND &quot;stop_name&quot; !=
'Berwick Railway Station (Berwick)'</blockquote>
<p lang="en-US" class="western"><a name="ZOTERO_BREF_dyxRGpAkYgsV"></a>
2021 Australian Census data with meshblock boundaries was then loaded
as a .shp file together with a .csv file containing a list of
meshblocks in Victoria and their respective person counts. Following
these being clipped to the Greater Melbourne boundary<a class="sdfootnoteanc" name="sdfootnote1anc" href="#sdfootnote1sym"><sup>1</sup></a>
(Municipal Association of Victoria 2024), these were joined using the
QGIS join tool by MB_CODE21 to allow analysis by person by per
meshblock.</p>
<p lang="en-US" class="western">The street network for study area was
then extracted from OpenStreetMap using the OSMnx tool.  Data
extracted were the “walk” network using the code below:</p>
<blockquote lang="en-US" class="western">import networkx as nx</blockquote>
<blockquote lang="en-US" class="western">import osmnx as ox</blockquote>
<blockquote lang="en-US" class="western">place = “Melbourne,
Australia”</blockquote>
<blockquote lang="en-US" class="western">G =
ox.graph_from_place(place,
network_type=”walk”)<span lang="en-AU"><br/>
ox.save_graph_geopackage(G,
filepath=&quot;./data/melbournestreetnetwork.gpkg&quot;)</span></blockquote>
<p lang="en-US" class="western">Ways with access restrictions (i.e.
access=no, private, permit or permissive) are filtered and excluded
from analysis. Freeways and freeway on-ramps were excluded as they do
not allow pedestrian access. Proposed, under construction, disused
and other roads not available for pedestrian access were also
excluded.</p>
<p lang="en-US" class="western">The Service area (from layer) tool
from QGIS was used with the following settings:</p>
<p lang="en-US" style="line-height: 100%; margin-bottom: 0.11cm; page-break-before: always">
<font size="2" style="font-size: 10pt"><b>Figure 1: Settings used for
Service Area (From Layer) tool in QGIS </b></font>
</p>
<p lang="en-US" class="western"><a name="ZOTERO_BREF_qHw4MmQ46awg"></a><a name="ZOTERO_BREF_tIiHlqWtaxdh"></a>
T<img src="file:///tmp/lu9601hrzc.tmp/lu9601hs05_tmp_68a7f4d0.png" name="Image1" align="left" width="415" height="275">
  <br clear="left"/>
</img>
he
distance of 800 metres is calculated along available streets, paths
and other infrastructure. The figure comes from general practice used
in Australia to calculate catchments for public transport stops
(Department of Urban Affairs and Planning 2001; Department of
Transport and Main Roads 2024; Scheurer et al. 2017). Research
specific to Melbourne reinforces this distance as reasonable for
people accessing public transport stops and stations of all types
with mean walking distances of between 360 and 721 metres for stops
and stations (Eady and Burtt 2019).</p>
<p lang="en-US" class="western"><a name="ZOTERO_BREF_6ZQd90NSDDeR"></a>
<span lang="en-AU">The default walking speed for this analysis was
set at 5km/h. This is consistent with the adopted guidelines in
Victoria to calculate speeds of people walking between 1.2 and 1.5
metres per second (Truong et al. November 2018)</span>.</p>
<p lang="en-US" class="western">The Service Area (From Layer) tool
was run for all railway stations, tram stops and bus stops in
separate layers. These layers were combined into one for ease of
analysis.</p>
<p lang="en-US" class="western">The resulting network, consisting of
ways, was then used to clip mesh blocks and specify a service area.<span lang="en-AU">
This was done using the ‘Extract by Location’ tool (intersect).</span></p>
<p lang="en-US" class="western"><a name="ZOTERO_BREF_BnIeigBGxLpb"></a>
The population of all mesh blocks within the Greater Melbourne
boundary outlined earlier was recorded at 4,840,337 in the 2021
Australian Census (Australian Bureau of Statistics 2021).</p>
<div id="sdfootnote1"><p lang="x-none" class="sdfootnote-western"><a class="sdfootnotesym" name="sdfootnote1sym" href="#sdfootnote1anc">1</a>Defined
	as local government boundaries within ‘metropolitan Melbourne’,
	as defined by the Municipal Association of Victoria 
	</p>
</div>
</body>
</html> A custom Python environment in which to run the gtfs_functions script was created – ‘gtfsanalysis’. This was to enable an older version of Python 3.8 to run that is compatible with the script and necessary dependencies. 
First the Python package was installed and package imported using the code below:
pip install gtfs_functions
python 
from gtfs_functions import Feed
Then the GTFS file was imported using the code below:
gtfs_path = ‘data/1/google_transit.zip’
The following code was then used to define time windows as specified above in Table 5:
time_windows = [0, 7, 9, 16, 18, 22, 24]
or
time_windows = [0, 9, 19, 24]
This was then used to return stop frequencies within a specific date range by the specified time windows:
feed = Feed(gtfs_path, start_date='2023-12-28', end_date='2023-12-28', time_windows=time_windows)
stop_freq = feed.stops_freq
As both weekend and weekday buckets cannot be included in the same script, this process had to be repeated twice for each GTFS file.
Results were exported from Python as a GeoJSON file using the Geopandas module and the following code:
stop_freq.to_file('stops_freq_<day_type>_<GTFS file number>_<working name>.geojson', driver='GeoJSON')
This was repeated for all relevant GTFS files provided by DTP. Each .zip file contains a separate transport mode, shown in Table 6 below.
Table 6: Organisation of Victorian GTFS files (Victorian Department of Transport & Planning 2023)
File number
Mode(s) included
Included in analysis?
1
Regional V/Line rail services
Yes (part)
2
Metropolitan rail services
Yes
3
Metropolitan tram services
Yes
4
Metropolitan bus services
Yes
5
Regional V/Line coach services
No
6
Regional town bus services
No
7
Flexiride
No
8
Night Bus
No
9
(Not used)
No
10
Interstate
No
11
SkyBus
No
Once public transport stops for each of the four categories with a high frequency service were identified, these were loaded into QGIS as points in four separate files – one each for regional train, metropolitan train, tram and bus. Note that regional train services were clipped to the Greater Melbourne boundary.
The working QGIS file was reprojected to VicGrid GDA 2020 (EPSG:7899) for consistency, ease of use and to coordinate units of measurement.
All data points were loaded into QGIS as separate files by mode, day and time bucket.
Stops and stations with ‘turn-up-and-go’ service was extracted by using the frequency=* field and window=* to filter. This was done using the following formula:
‘window" = '9:00-16:00' 
AND "mins_per_trip" <= 10
For metropolitan rail, additional filters were used to exclude Hallam and Berwick Railway Stations to account for disruptions at the time:
"window"  = '9:00-19:00'
AND "min_per_trip" <= 10
AND "stop_name" != 'Hallam Railway Station (Hallam)'
AND "stop_name" != 'Berwick Railway Station (Berwick)'
2021 Australian Census data with meshblock boundaries was then loaded as a .shp file together with a .csv file containing a list of meshblocks in Victoria and their respective person counts. Following these being clipped to the Greater Melbourne boundary[1](https://github.com/philam/frequentptcode/wiki/_new#sdfootnote1sym) (Municipal Association of Victoria 2024), these were joined using the QGIS join tool by MB_CODE21 to allow analysis by person by per meshblock.
The street network for study area was then extracted from OpenStreetMap using the OSMnx tool.  Data extracted were the “walk” network using the code below:
import networkx as nx
import osmnx as ox
place = “Melbourne, Australia”
G = ox.graph_from_place(place, network_type=”walk”)
ox.save_graph_geopackage(G, filepath="./data/melbournestreetnetwork.gpkg")
Ways with access restrictions (i.e. access=no, private, permit or permissive) are filtered and excluded from analysis. Freeways and freeway on-ramps were excluded as they do not allow pedestrian access. Proposed, under construction, disused and other roads not available for pedestrian access were also excluded.
The Service area (from layer) tool from QGIS was used with the following settings:
Figure 1: Settings used for Service Area (From Layer) tool in QGIS 

![](https://philipmallis.com/wp-content/uploads/2024/10/QGIS_service_area_parameters.png)

The distance of 800 metres is calculated along available streets, paths and other infrastructure. The figure comes from general practice used in Australia to calculate catchments for public transport stops (Department of Urban Affairs and Planning 2001; Department of Transport and Main Roads 2024; Scheurer et al. 2017). Research specific to Melbourne reinforces this distance as reasonable for people accessing public transport stops and stations of all types with mean walking distances of between 360 and 721 metres for stops and stations (Eady and Burtt 2019).
The default walking speed for this analysis was set at 5km/h. This is consistent with the adopted guidelines in Victoria to calculate speeds of people walking between 1.2 and 1.5 metres per second (Truong et al. November 2018).
The Service Area (From Layer) tool was run for all railway stations, tram stops and bus stops in separate layers. These layers were combined into one for ease of analysis.
The resulting network, consisting of ways, was then used to clip mesh blocks and specify a service area. This was done using the ‘Extract by Location’ tool (intersect).
The population of all mesh blocks within the Greater Melbourne boundary outlined earlier was recorded at 4,840,337 in the 2021 Australian Census (Australian Bureau of Statistics 202[1](https://github.com/philam/frequentptcode/wiki/_new#sdfootnote1anc)).