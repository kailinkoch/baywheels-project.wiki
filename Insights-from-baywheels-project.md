# How Has COVID-19 Changed Bike Share Behavior in San Francisco?
## Backstory
As a former BayWheels bike commuter in San Francisco, I was curious how bike behavior changed with COVID-19. Lyft runs BayWheels, a bike share service in the Bay Area.

Research Question: How has COVID-19 changed BayWheels user behavior?

## The Data
* The publicly available BayWheels trip data is available here. 
* I combined data from January to June 2020 for this analysis. For plotting, I used the trip's starting coordinates. I removed partial weeks of data and records with invalid coordinates. Check out my github for more details.
* I designate January 1 - March 16 as "before COVID-19", because the shelter in place ordinance took effect on March 17. March 17 - June 30 I consider to be "since COVID-19".
* My implementation of the gif of bike behavior by zip code was heavily influenced by this Medium article. Full sources in GitHub.

## Findings
I. The number of rides declined steeply with COVID-19, and has only minimally rebounded.
Rides declined steeply in March and have rebounded, but nowhere near the levels earlier in 2020.The daily ride average has dropped 70% since COVID-19.

Observations
* The March drop in rides aligns closely with the shelter in place order, which took effect March 17th.
* The decline actually began ahead of the shelter in place order, which may have been driven by multiple factors. Salesforce, LinkedIn and other tech companies required employees to work remotely in early March. Additionally, BayWheels raised it's prices at the end of February, which caused some members to cancel their membership. 
* The most acute drop in rides came from rides started in SOMA and downtown area of San Francisco.
* From late March to June, there was an increase in rides, but the peak was still less than half of the ride volume of previous weeks in 2020.

II. Since COVID-19, the top stations for rides are farther from transit centers and closer to parks.
* Top stations before COVID-19Top stations since COVID-19
* Observations
* Before COVID-19, the most popular stations were centered around transit hubs like the Caltrain station and BART stations, and most were downtown or in SOMA (South of Market).
* Since COVID-19, some of the most popular stations are farther from downtown. A few are located close to parks, including Golden Gate Park and Dolores Park.

III. Since COVID-19, more rides occur on weekend days than weekdays, contrary to before COVID-19.
* Since COVID-19, weekday rides are less prevalent than weekend day rides.The daily ride average is higher for a week day than a weekend day before COVID-19.Observations
* Before COVID-19, the average weekday had 43% more rides than the average weekend day.
* Since COVID-19 the average weekday had 27% fewer rides than the average weekend day.

Conclusions
* COVID-19 has greatly changed the volume, concentration and timing of BayWheels rides in San Francisco. 
* There are many fewer rides since COVID-19, and they are less concentrated in downtown areas.
* More rides are started in different parts of the city, such as around Golden Gate Park.
* More rides have occurred on weekend days than weekdays, reversing behavior from before COVID-19.