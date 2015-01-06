# Data exploration tool for Dutch rowing regattas. 
The projects’ goal is to scrape Dutch rowing regatta data from the web and use it to create an interactive website allowing various types of data exploration.

Rowing results differ greatly as races are influenced by many (mainly weather) factors. To be able to compare races at an Olympic level, it is common to judge results on their percentage compared to the world’s best time (WBT). But: to compare a lightweight novice to an Olympic heavyweight would not be that useful. Therefore, comparing races based on the fastest time rowed in a certain field would make more sense. (The field’s best time in the dataset, **FBT** from now on)

### Functionality

As a start, I will be using data from all regattas rowed on ‘De Bosbaan’ in Amsterdam during season ‘13-‘14. The site should, at the very minimum, support the following explorations:

##### Select a regatta:
* Show average FBT percentage of the entire regatta (to be able to compare how ‘fast’ different regattas have been)
* Show FBT percentages per regatta field – allowing users to compare a field’s results versus the average regatta result.
   
##### Select a person:
* Show his/her race history (Which regatta, when, with whom, finishing time)

As the website develops it will be possible to add additional features, like:
* Show the weather data at the day of the regatta
* Find which lanes were most likely to win a race 

* Add other regattas to the dataset
* Show a trend in boat-type popularity
* Show a trend in M, LM, W, LW participations

### Data
Dutch rowing regatta data is available on two websites:
* https://time-team.nl/informatie/uitslagen 
* http://uitslagen.knrb.nl/nl/

Weather data is available on:
* http://www.knmi.nl/klimatologie/daggegevens/selectie.cgi 

### Obstacles
* Not sure whether the sites containing the rowing regatta results are (easily) scrape-able.  
* The weather can easily change during the day. Therefore, comparing the race results to the weather data might not be as accurate. Still, it’s better than not doing so. 


