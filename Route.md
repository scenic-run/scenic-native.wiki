This is the definition of what constitutes a route in our data.

### Data:
* mapData
  * waypoints[]
  * roundTrip - I think we should only allow round trips but can be discussed
* seasonalData
  * whenToUse: SeasonEnum[]
  * bestSeason: seasonEnum
* ratingData
  * overall
  * access
  * beauty
  * insect
  * family
* Ratings[] - has many user reviews that have ratingData but also notes