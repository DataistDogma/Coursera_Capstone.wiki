# Australian Suburb Recommendation Engine

## Section 1 - Background and problem statement

Recommendation engines provide users with lists of items they may be interested in. Media streaming platforms like Netflix use a recommendation engine to list movies a user may be interested in based on the movies they have watched in the past, and retailers use similar techniques to provide lists of items similar to items a user has bought in an attempt to encourage additional purchases.
 
In his book ‘Who’s your city’, Richard Florida puts forward a compelling case that choosing a place to live is as important as choosing a spouse or a career. It’s certainly more important than the next television series you’ll binge-watch.

People may have some idea of cities, suburbs or towns they like, either from personal experience or recommendations from friends, but there may be many similar places they have not considered. 

This project aims to solve the following problem; which suburbs are similar to the suburb I am currently interested in living in? 

The audience for this solution would be anyone considering spending time in a given suburb. Typical use cases could be:
-	Prospective property buyers using online real estate search tools
-	Travelers deciding where to stay on a holiday 
-	Students considering studying in a new city

## Section 2 - Approach to the use of Data

This recommendation engine focuses on Australian cities and towns.

There is extensive publically available data for any given city, suburb or town which could be used in a recommendation engine. This includes demographic information such as age, income & cultural background as well as information on amenities such as that provided by the Foursquare Places API.

This project will utilize three primary data points to determine how similar other suburbs are to the given suburb:

* A. Foursquare Places API -  current data on the venues (cafes, restaurants, parks, amenities etc) most often found in the suburb
* B. Australian Bureau of Statistics API – data on the cultural background (i.e. ancestry) of the people in the suburb
* C. RealestateVIEW.com.au – Age and income demographics of the suburb

Each suburb will be assigned four data points:
1. A Cluster representing a group suburbs similar venues/amenities
1. A Cluster representing a group of suburbs with a cultural background 
1. A value representing the relative wealth of the suburb (in this case median weekly income)
1. A value representing the Age demographic of the suburb (in this case median Age)

This project will use K-Means clustering from Scikit-learn to cluster venue and cultural data, the pandasdmx package to interface with the Australian Bureau of Statistics API for cultural background information, and the Beautiful Soup package to scrape demographic information from the web.
This data will be normalized and sorted, and the top 10 similar suburbs to a given suburb will be provided. 

### Postcode/Suburb list

Lists of Australian postcodes and suburbs are available online on many websites. This project uses the file from http://www.corra.com.au/australian-postcode-location-data/ on Github. 
For simplicity the project will restrict the geographical area to the suburbs within the City of Greater Melbourne (the second largest city in Australia).

### Foursquare Places API

The project will utilize the ‘Explore’ Endpoint of the API, which takes a location and returns a list of venue recommendations within a given radius

### Australian Bureau of Statistics (ABS) API

The ABS provides extensive time-series demographic data for Australia through a publicly available API based on the SDMX-JSON standard. This includes summaries of demographic information across Australia at a number of levels, including ‘Regional Area level 2’ which is approximate to a Suburb. 
The dataset includes many attributes relating to cultural background. For the purpose of this project item ‘T09 Ancestry by Birthplace of Parents’ has been chosen as a proxy for cultural background

### RealestateVIEW.com.au

Most real estate search tools offer suburb profiles which include information prospective buyers/renters would typically be interested in, such as recent sold prices as well as demographic information. This project will utilize limited demographic information scraped from RealestateVIEW.com.au; Median Age and Median Weekly Income.

## Section 3 - Methodology

My approach to this problem consisted of 5 key steps:

| Step | Description | Inference and challenges |
| --- | --- | --- |
| 1 | Pull a list of Australian suburbs into a dataframe | The postcode file required some cleanup; each row represents a Distribution Centre (dc) rather than a suburb or postcode. As a list of unique suburbs, the data was filtered for unique suburbs and unnecessary columns ('dc' and 'type' column) removed|
| 2 | For each suburb in step 1, use the Explore Endpoint of the Foursquare API to get a list of venues in the suburb. Use the K-Means algorithm in Scikit-learn to assign a cluster to each suburb based on the most prevalent types of venues returned. | Previous experience with the Foursquare API related to New York City and Toronto, so I had to confirm that the endpoint provided relevant and comprehensive recommendations for Australian cities. Sample testing conducted to ensure that the API returned expected results was successful. For example, inner city suburbs top venues were cafes/bars/restaurants, the Italian suburbs of Melbourne featured large numbers of Italian restaurants. Similar sample testing was conducted for the clusters assigned by the K-Means algorithm. |
| 3 | Request demographic information for all suburbs, specifically Ancestry information by parents place of birth, from the Australian Bureau of Statistics using their API and use the K-Means algorithm in Scikit-learn to assign a cluster to each suburb based on the most common ancestry types| Significant exploratory analysis was required to get the API to function correctly, due to the breadth and multiple dimensions of the data provided. The 'region codes' they use for each suburb as well as the codes used to denote Ancestry had to be decoded. This code mapping was only available ABS.Stat in xml format, so an xml parser needed to be used to get the relevant suburb names and ancestry codes and merge them into the dataset. Through trial and error a K value of 10 was chosen as 10 clusters seemed to cover the cultural differences between suburbs. This 'Ancestry Cluster' was merged into the suburb list from Step 1|
| 4 | For each suburb, create a url for respective suburb profile in https://propertydata.realestateview.com.au. Using the Beautiful Soup package, scrape Median Age and Median Weekly Income for the suburb and merge this into the suburb list from step 1 | Exploratory analysis was required to ascertain which level of the suburb profile pages 'tree' contained the required information.|
| 5 |  Normalise the complete data, which includes suburb, 'Venues Cluster', 'Ancestry Cluster', median weekly income and median age. Define a function which, for a suburb in that data, finds the closest 10 suburbs based on the difference of the sum of all the columns. | The MinMaxScalar function from Scikit-Learn was used for normalization of the data |

## Section 4 - Results

Sample testing confirmed the accuracy of the model. Having lived in many suburbs of Melbourne throughout my life, I was able to input suburbs which have certain characteristics and found similar suburbs returned. 

Example results include:

* Suburbs with a reputation of being wealthy and homogeneous were grouped recommended together. When I input 'Toorak', the wealthiest suburb, the recommender returned the following:

|  |	postcode	|suburb	| state	|Venues Cluster	|Income	|Age	|Ancestry Cluster|
| --- | --- | --- | -- | --- | --- | --- | --- |
|4	|3206|	albert park|	VIC|	2.0|	2263.00|	43|	2.0|
|17	|3147|	ashburton|	VIC|	2.0|	2251.00|	39|	1.0|
|33	|3193|	beaumaris|	VIC|	2.0|	2214.00|	46|	2.0|
|45	|3193|	black rock|	VIC|	2.0|	2109.00|	46|	2.0|
|61	|3187|	brighton east|	VIC|	2.0|	2065.00|	44|	2.0|
|172	|3146|	glen iris|VIC|	2.0|	2195.00| 37|	2.0|
|204	|3079|	ivanhoe east	|VIC|	2.0|	2495.00|	43|	1.0|
|310	|3207|	port melbourne|	VIC|	2.0|	2190.00	|40|	2.0|
|377	|3142|	**toorak**|	VIC|	2.0|	2311.00|	45|	2.0|
|398	|3096|	wattle glen|	VIC|	2.0|	1927.00|	42|	2.0|

* Suburbs which are lower income and ethnically diverse were recommended together. When I input 'Dandenong', an outer suburb of Melbourne with a large African and East Asian population, the following similar suburbs were recommended:

|  |	postcode	|suburb |	state	|Venues Cluster	|Income	|Age	|Ancestry Cluster|
| --- | --- | --- | -- | --- | --- | --- | --- |
|88	|3023	|caroline springs	|VIC	|4.0	|1816.00	|33	|6.0|
|114	|3048	|coolaroo	|VIC	|4.0	|902.00	        |36     |7.0|
|122	|3175	|**dandenong**	|VIC	|4.0	|1026.00	|32	|6.0|
|127	|3023	|deer park	|VIC	|4.0	|1245.00	|34	|7.0|
|179	|3046	|hadfield	|VIC	|4.0	|1137.00	|38	|6.0|
|222	|3137	|kilsyth	|VIC	|4.0	|1338.00	|39	|5.0|
|252	|3048	|meadow heights	|VIC	|4.0	|1044.00	|31	|9.0|
|282	|3174	|noble park	|VIC	|3.0	|1108.00	|34	|6.0|
|335	|3064	|roxburgh park	|VIC	|4.0	|1358.00	|29	|7.0|
|363	|3020	|sunshine west	|VIC	|4.0	|1147.00	|36	|7.0|

* Inner city 'hipster' suburbs were also recommended together:

|  |	postcode	|suburb |	state	|Venues Cluster	|Income	|Age	|Ancestry Cluster|
| --- | --- | --- | -- | --- | --- | --- | --- |
|66|	3057|	brunswick east|	VIC|	0.0|	1726.00|	32|	1.0|
|108|	3068|	clifton hill|	VIC|	0.0|	2272.00|	36|	5.0|
|110|	3058|	coburg	|       VIC|	0.0|	1638.00|	35|	6.0|
|135|	3008|	docklands|	VIC|	0.0|	1868.00|	30|	1.0|
|159|	3068|	fitzroy north|	VIC|	0.0|	1920.00|	36|	5.0|
|185|	3123|	hawthorn east|	VIC|	0.0|	1976.00|	34|	2.0|
|311|	3181|	**prahran**	|       VIC|	0.0|	1850.00|	33|	4.0|
|317|	3054|	princes hill|	VIC|	0.0|	1857.00|	36|	1.0|
|350|	3141|	south yarra|	VIC|	0.0|	1813.00|	32|	2.0|
|414|	3085|	yallambie|	VIC|	1.0|	1871.00|	35|	4.0|

## Section 4 - Analysis and discussion

There are myriad other possible features that could be used to predict similar suburbs. For example:
* Size of houses, using number of bedrooms or land size. This data is available from similar sources to the data used in this project
* Labour force demographics i.e. the employment profile of the region
* Distance from the nearest Central Business District, obtainable from Geographic data providers
* Crime statistics
* etc.

The model could also be tuned by appropriately weighting the different features. For example, a user may be interested in any suburb which is 'lively', i.e. has lots of restaurants and bars, regardless of the demographics of the people living there. For example, Venice in Italy has lots of great restaurants but not many of the people frequenting those restaurants actually live in Venice. 
It may even be possible to adjust the weights dynamically by inferring the needs of the user entering the target suburb. For example, a user who selects a suburb which has one feature that is an 'outlier' of that particular data may want to weight that feature more heavily. Someone who is looking other suburbs similar to the Wealthiest suburb probably puts more weight on wealth as a feature. 

Further personalisation could be incorporated if the model is deployed in a context where individual user preferences are available. For example, if the engine is part of a real estate search tool, recent searches by the user could be an additional feature in the recommendations. 

## Section  5 - Conclusion

Using the four features selected to build a recommendation system for suburbs was effective, and the core components relatively straightforward to develop. The real challenges lie in sourcing and munging appropriate data and interfacing with complex APIs. There are many options to further develop and refine the underlying model.