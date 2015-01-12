# Data exploration tool for Dutch rowing regattas.
## Goal 
The projects’ goal is to scrape Dutch rowing regatta data from the web and use it to create an interactive website allowing various types of data exploration.

## Context
Rowing results differ greatly as races are influenced by many (mainly weather) factors. To be able to compare races at an Olympic level, it is common to judge results on their percentage compared to the world’s best time (WBT). But: to compare a lightweight novice to an Olympic heavyweight would not be that useful. Therefore, comparing races based on the fastest time rowed in a certain field would make more sense. (The field’s best time in the dataset, **FBT** from now on). //EDIT: how to calculate FBT - from speed?

## Functionality
As a start, I will be using data from all regattas rowed on ‘De Bosbaan’ in Amsterdam during season ‘13-‘14. The site should, at the very minimum, support the following explorations:
##### Select a regatta:
* Show average FBT percentage of the entire regatta (to be able to compare how ‘fast’ different regattas have been)
* Show FBT percentages per regatta field – allowing users to compare a field’s results versus the average regatta result.
* Find which lanes were most likely to win a race, is there any lane advantage?

##### Select a person:
* Show his/her race history (Which regatta, when, with whom, finishing time)

As the website develops it will be possible to add additional features, like:
* Show the weather data at the day of the regatta
* Add other regattas to the dataset
* Show a trend in boat-type popularity
* Show a trend in M, LM, W, LW participations

## Examples

For the average FBT of all regattas a simple bar graph could do. When one would click on an individual regatta, the graph should change into something like this: 

v1: simple
![FBT graph](https://raw.githubusercontent.com/ThijsSchouten/Dataproject/master/img/veldscore.jpg)
v2: more like it
![FBT graph](https://raw.githubusercontent.com/ThijsSchouten/Dataproject/master/img/FBT_avg.jpg)

(note: LN2x, SA8+ etc are the names of different fields in rowing- which I'll explain on the website)


## Data
Dutch rowing regatta data is available on two websites:
* https://time-team.nl/informatie/uitslagen 
* http://uitslagen.knrb.nl/nl/

Weather data is available on:
* http://www.knmi.nl/klimatologie/daggegevens/selectie.cgi 

## Obstacles
First off, the data is available. Yet, it will definitely be a problem scraping it as the dataset is quite big. Especially the data on time-team is formatted with many td's without obvious id's.

One of the additional features, weather data, is almost impossible to find for the exact time a heat has been rowed. The weather can easily change during the day. Therefore, comparing the race results to 'global' weather data might not be as accurate. Still, it’s better than not doing so. 

