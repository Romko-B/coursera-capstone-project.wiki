INTRODUCTION

Background

When one is going to start a new business, especially offline business, they face the problem of its location. Why it can be a problem? There is a number of issues to solve. Some of them: who is a target of the business product and is the business close enough to a client (the target audience), how many competitors are around, and so on. 

Problem

In this particular case the description of the problem will sound as follows: To find a perfect location for a cafeteria in the city of Toronto, Canada. Main questions to answer will be: 1.who is the main customer and where are they located? 2. who are competitors and what is their number? 
To answer the first question: we suppose that the main target of the cafeteria would be tourists who settle in hotels of Toronto. The task is to find the location where there is the highest number of hotels.
To answer the second question: the task is to search for other cafeterias around the found locations and find the location with the smallest number of cafeterias around.

Interest

The data will be interesting for an entrepreneur willing to start a cafeteria business in the city of Toronto, Canada.

DATA AQASION AND CLEANING

Data source

1. the data about Toronto boroughs and neighbourhoods from wikipedia:
https://en.wikipedia.org/wiki/List_of_postal_codes_of_Canada:_M 
2. geografical coordinates data:
http://cocl.us/Geospatial_data
3. data about hotels and cafes location in Toronto
www.foursquare.com

Data cleaning

The data from the source described above contains a lot of unnecessary information. That is why it is good to use data cleaning methods in order to filter out the particular data necessary to solve the problem.
Thus, we clean the data about Toronto boroughs and neighbourhoods and leave only Postal Code, Borough and Neighbourhood information. We also combine it with geographical coordinates data in order to find latitude and longitude of each Neighbourhood postal code which will be used to present the map of Toronto neighbourhoods.
We clean the data from foursquare source as well. Generally, we need only the number of hotels and cafes in each particular neighbourhood, and this is the cleaned data we mine from the source.

Feature selection
As e result we get in total the information about 103 neighbourhoods, 438 hotels and 503 cafes in Toronto.

EXPLORATORY DATA ANALYSIS

Calculation of target variable

With the data mined we are capable to calculate the number of hotels and the number of cafes in each neighbourhood of Toronto.

Rating index calculation

To figure out what is the best location for a new cafeteria we need to find neighbourhood with the highest number of hotels (where tourists are settled - the target audience) and the lowest number of cafes (potential competitors). We use a simple mathematical calculation (number of hotel - number of cafes) to calculate the ration which will show us the best location. As high the ratio is as better location for the business. In this situation it might happen occur that location with low number of hotels have the same ratio as locations with high number of hotels, what makes the ratio not indicative enough. For this reason, we calculate the optimal ratio (OptIndex) which is the found ratio plus number of hotels. This optimal ratio allows us to rate the locations in an order from high to low number of hotels around it and in an order from low to high number of cafes, which has higher identification level of locations rating.

RESULTS

Based on Exploratory data analysis we calculate result of our research, which is a table of neighbourhood of Toronto rated to be the best location for a new cafeteria to open. These ones which highly rated have the highest number of hotels around (target audience) and the lowest number of cafes around (competitors).
We also present top 5 neighbourhoods on the map of Toronto, which are: 
Richmond, Adelaide, King, 
Toronto Dominion Centre, Design Exchange,
First Canadian Place, Underground city
Garden District, Ryerson
Harbourfront East, Union Station, Toronto Islands.

CONCLUSION

The project gives an potential entrepreneur willing to start a cafeteria business in Toronto the list of locations rated based on the quantitive level of target audience as well as competitors. This information is considered to be highly useful for such kind of business as a cafeteria.

 
