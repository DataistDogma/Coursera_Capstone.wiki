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

