# How Has COVID-19 Changed Bike Share Behavior in San Francisco?
As a former BayWheels bike commuter in San Francisco, I was curious how bike behavior changed with COVID-19. Lyft runs [BayWheels](https://www.lyft.com/bikes/bay-wheels), a bike share service in the Bay Area.

Research Question: How has COVID-19 changed BayWheels user behavior?

## The Data
* The publicly available BayWheels trip data is available [here](https://s3.amazonaws.com/baywheels-data/index.html). 
* I combined data from January to June 2020 for this analysis. For plotting, I used the trip's starting coordinates. I removed partial weeks of data and records with invalid coordinates. Check out my [README](https://github.com/kailinkoch/baywheels-project/blob/master/README.md) for more details.
* I designate January 1 - March 16 as "before COVID-19", because the shelter in place ordinance took effect on March 17. March 17 - June 30 I consider to be "since COVID-19".
* My implementation of the gif of bike behavior by zip code was heavily influenced by this [Medium Article](https://medium.com/@tyreus/visualizing-the-spread-of-the-2019-coronavirus-with-python-7e63230f9505). Full sources in [README](https://github.com/kailinkoch/baywheels-project/blob/master/README.md) .

## Findings
### I. The number of rides declined steeply with COVID-19, and has only minimally rebounded.
Rides declined steeply in March and have rebounded, but nowhere near the levels earlier in 2020.The daily ride average has dropped 70% since COVID-19.


![rides_by_week_by_zip](https://github.com/kailinkoch/baywheels-project/blob/master/charts/baywheels-byweek-byzip.gif)
![rides_by_week_2020](https://github.com/kailinkoch/baywheels-project/blob/master/charts/baywheels_rides_by_week_2020.png)
![rides_by_day_march](https://github.com/kailinkoch/baywheels-project/blob/master/charts/baywheels_rides_by_day_march_2020.png)

### Observations
* The March drop in rides aligns closely with the shelter in place order, which took effect March 17th.
* The decline actually began ahead of the shelter in place order, which may have been driven by multiple factors. Salesforce, LinkedIn and other tech companies required employees to [work remotely](https://www.sfgate.com/bayarea/article/coronavirus-Bay-Area-companies-work-from-home-news-15111144.php) in early March. Additionally, BayWheels [raised its prices](https://medium.com/@baywheels/sf-ebike-pricing-details-1b97667f1e5a) at the end of February, which caused some members to [cancel their membership](https://www.sfexaminer.com/news/i-canceled-my-membership-customer-backlash-after-lyft-hikes-bay-area-bikeshare-prices/). 
* The most acute drop in rides came from rides started in SOMA and downtown area of San Francisco.
* From late March to June, there was an increase in rides, but average daily rides was down 70% since COVID-19

> ![avg_rides_by_day](https://github.com/kailinkoch/baywheels-project/blob/master/charts/avg_daily_rides.png)

### II. Since COVID-19, the top stations for rides are farther from transit centers and closer to parks.
![top_stations_map](https://github.com/kailinkoch/baywheels-project/blob/master/charts/top_stations_mapped.png)
* Top stations before COVID-19
> ![top_stations_before_covid](https://github.com/kailinkoch/baywheels-project/blob/master/charts/top_stations_before_covid19.png)
* Top stations since COVID-19
> ![top_stations_after_covid](https://github.com/kailinkoch/baywheels-project/blob/master/charts/top_stations_since_covid19.png)

### Observations
* Before COVID-19, the most popular stations were centered around transit hubs like the Caltrain station and BART stations, and most were downtown or in SOMA (South of Market).
* Since COVID-19, some of the most popular stations are farther from downtown. A few are located close to parks, including Golden Gate Park and Dolores Park.

### III. Since COVID-19, more rides occur on weekend days than weekdays, contrary to before COVID-19.

![rides_day_before_covid](https://github.com/kailinkoch/baywheels-project/blob/master/charts/baywheels_rides_by_dayofweek_before_covid19_2020.png)
![rides_day_since_covid](https://github.com/kailinkoch/baywheels-project/blob/master/charts/baywheels_rides_by_dayofweek_since_covid19_2020.png)
>![avg_daily_rides_day](https://github.com/kailinkoch/baywheels-project/blob/master/charts/avg_daily_rides_day_type.png)
* Since COVID-19, weekday rides are less prevalent than weekend day rides.The daily ride average is higher for a week day than a weekend day before COVID-19.
### Observations
* Before COVID-19, the average weekday had 43% more rides than the average weekend day.
* Since COVID-19 the average weekday had 27% fewer rides than the average weekend day.

## Conclusions
* COVID-19 has greatly changed the volume, concentration and timing of BayWheels rides in San Francisco. 
* There are many fewer rides since COVID-19, and they are less concentrated in downtown areas.
* More rides are started in different parts of the city, such as around Golden Gate Park.
* More rides have occurred on weekend days than weekdays, reversing behavior from before COVID-19.