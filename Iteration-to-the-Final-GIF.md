## Attempt 1: The Working Prototype
### pros
* got a working gif
* successfully plotting points on a map and coloring based on number of rides
* title showing day being displayed dynamically

### cons
* color scale is confusing (is pink high? how does pink relate to blue?)
* no legend - what does any of this mean?
* shapes: it looks like there are bikes on treasure island because of the SF city shape file. However, there are no bikes there. This is not great
* variation: because the values are so disparate (tons of bikes in SF, very few in SJ), the color variation isn't clear. SF seems to always stay the same.

![first_attempt_gif](https://github.com/kailinkoch/baywheels-project/blob/master/charts/old_gifs/baywheels.gif)



## Attempt 2: The Color Adjustment
### pros
* slightly better color scale
* legend of what colors mean

### cons
* haven't solved the shape or variation problem from attempt 1

![second_attempt_gif](https://github.com/kailinkoch/baywheels-project/blob/master/charts/old_gifs/baywheels-project-colorbar.gif)

## Attempt 3: Changing the Area
### pros
* now focused specifically on zips in SF. At this scale, can see more meaningful variation
* cutting the data by week rather than by day made it easier to see COVID related changes (rather than variation between week days vs weekend days)
* changed image sizing so it's not so boxy

### cons
* the week labels aren't very helpful (what is 'week 1'?)
* the weeks are ordering incorrectly (1, 10, 11, 12, 13, 14, 2)

![](https://github.com/kailinkoch/baywheels-project/blob/master/charts/old_gifs/baywheels-project-zips-fin.gif)

## Attempt 4: Rename Weeks, Add all the Data

### pros
* now we can see the results by weeks
* having the data for April - June lets us visualize the resurgence in rides after the shelter-in-place

### cons
* partial weeks at the beginning and end of the dataset lead to artificial drops
* title needs a space

![](https://github.com/kailinkoch/baywheels-project/blob/master/charts/old_gifs/baywheels-project-zip-week.gif)

## Attempt 5: Final, Removing Partial Weeks

### pros
* now we can see the full weeks and the title is fixed!

### cons
* I still think more granularity within a zip code could be pretty interesting to visualize. Next round!
![](https://github.com/kailinkoch/baywheels-project/blob/master/charts/baywheels-byweek-byzip.gif)