# Exploration tool for Dutch rowing regatta data
## Goal 
The projects’ goal is to scrape Dutch rowing regatta data from the web and use it to create an interactive website allowing people to become more familiar with rowing data.
## Functionality
The website supports three visualizations, the first:

![Heat Comparison]( https://raw.githubusercontent.com/ThijsSchouten/Dataproject/master/img/heat_comparison.PNG)

This visualization allows a user to compare crews based on their absolute finishing times. A maximum of three races can be added. The Y-scale changes to fit the domain of all the displayed races. Hovering over the races will show the absolute time rowed in addition to the names of people in the boat. A lower bar means a better score. This is a bit counter-intuitive. The x-axis is sorted based on the lane a crew starts in.  

Second:

![Regatta Results](https://raw.githubusercontent.com/ThijsSchouten/Dataproject/master/img/regatta_scores.PNG)

Rowing results differ greatly as races are influenced by many factors. To be able to compare races, it is common to judge results on their percentage compared to the field’s best time. But: to compare a lightweight novice to an Olympic heavyweight would not be that useful. Therefore, comparing races based on the fastest time rowed in a certain field would make more sense. (Found on the Y-axis). 

This visualization started as a point-cloud. By adding the vertical bars it became easier to “group” the different crews in a heat. Data about the boats can now be seen by hovering over the dots. The horizontal lines show the averages of the day, and the entire regatta. This can be used to compare different regattas.

Third:

![Lane Advantage](https://raw.githubusercontent.com/ThijsSchouten/Dataproject/master/img/lane_adv.PNG)

This last graph is about something a lot of rowers wonder about: is there any lane advantage on windy days? Depending on the wind/temperature, some lanes are faster than others. Sometimes this results in obvious differences though it is hard to actually prove it. This visualization attempts to do so. (But does lack the “real” statistics)
A wind-rose shows the average wind-direction and speed during that day. The graph’s Y access shows the time a race has started. The x axis shows the different lanes. Each dot represents a team. The dot’s radius shows the finishing position of the crew. The biggest dot represents the no.1, the smallest the no. last. 

## Data

Dutch rowing regatta scraped from:
* https://time-team.nl/informatie/uitslagen 

Weather data is free to download from:

* http://www.knmi.nl/klimatologie/daggegevens/selectie.cgi 

## Reflect

Though I'm not disappointed - I expected to do a bit more during this project. Maybe really focus on two or even one visualization. Make one work very well instead of three that can definitely be improved.

Code-wise there are some things I would change next time
* Load the JSON data once, not every time it is needed. 
* Instead of reloading an entire page, make the graph “transition” to the new state. This is way easier on the eyes. (And looks pretty)
* Focus more on the visualizations, less on text. (As this does take a lot of time)

Other ideas:
* Try to get access to the databases, instead of scraping the pages.

Possible other functionalities:
* Show a person’s race history (Which regatta, when, with whom, finishing time)
* Show a trend in boat-type popularity
* Show a trend in M, LM, W, LW participations
* Calculate mean and standard deviation for the graphs

