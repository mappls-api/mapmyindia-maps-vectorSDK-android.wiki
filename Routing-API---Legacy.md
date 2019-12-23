![MapmyIndia APIs](https://www.mapmyindia.com/api/img/mapmyindia-api.png)
# Routing API - Legacy
This will help to calculate driving routes between specified locations including via points based on route type(fastest or shortest), includes delays for traffic congestion , and is capable of handling additional route parameters like: type of roads to avoid, travelling vehicle type etc.

Class used for Routing is MapmyIndiaDirectionsLegacy. This class contains the static class Builder. Create the object of the MapmyIndiaDirectionLegacy.Builder class, which contains the method setOrigin() takes the origin point and the method setDestination() takes the destination point.

#### Java
```java
ArrayList<Point> coordinates=new ArrayList<>();

coordinates.add(Point.fromLngLat(80.502113, 8.916787));
coordinates.add(Point.fromLngLat(28.5505073, 77.2689367));

 MapmyIndiaDirectionsMatrix.builder()
       .clientAppName("APP")
       .profile(DirectionsCriteria.PROFILE_DISTANCE_TRAFFIC)
       .coordinates(coordinates)
       .build().enqueueCall(new Callback<DistanceResponse>() {
   @Override
   public void onResponse(Call<DistanceResponse> call, Response<DistanceResponse> response) {
       Timber.e(new Gson().toJson(response.body()));
   }

   @Override
   public void onFailure(Call<DistanceResponse> call, Throwable t) {
       t.printStackTrace();
   }
});
```
#### Kotlin
```kotlin
val coordinates : ArrayList1<Point> = ArrayList1()
coordinates.add(Point.fromLngLat(80.502113, 8.916787))
coordinates.add(Point.fromLngLat(28.5505073, 77.2689367))

MapmyIndiaDirectionsMatrix.builder()
       .clientAppName("APP")
       .profile(DirectionsCriteria.PROFILE_DISTANCE_TRAFFIC)
       .coordinates(coordinates)
       .build().enqueueCall(object : Callback<DistanceResponse> {
           override fun onResponse(call: Call<DistanceResponse>, response: Response<DistanceResponse>) {
Timber.e(Gson().toJson(response.body()))
              
}

           override fun onFailure(call: Call<DistanceResponse>, t: Throwable) {
               t.printStackTrace()

           }

       })
```
## Request Parameters
1.  `Origin` (Point): Inserts the specified position at the beginning of the coordinates list. If you've set other coordinates previously with setCoordinates() those elements are kept and their index will be moved up by one (the coordinates are moved to the right).    
2.  `Destination`(String): Appends the specified destination to the end of the coordinates list. If you've set other coordinates previously with setCoordinates() those elements are kept and the destination is added at the end of the list.   
3.  `Coordinates`(List<Point>): List of Point giving origin and destination(s) coordinates.   
4. `RouteType`(Integer): Optionally set the routeType of returned turn-by-turn text instructions. The default is {@code en} for English.   
5.  `Vehicle Type`(Integer):   
6.  `With Traffic`(Boolean):   
7.  `Avoid`(boolean avoidHighway, boolean avoidUnPavedRoads, boolean avoidFerries, boolean avoidTollRoads) :  
8.  `With Advice`(Boolean): Optionally, call if you'd like to include step information within route. 
9.  `Alternatives` (Boolean): Optionally, call if you'd like to receive alternative routes besides just one.  
10.  `OptimizedRoute`(Boolean):

## Response Codes {as HTTP response code}

**Success:**

1.  200: To denote a successful API call. 
2.  204: To denote the API was a success but no results were found.
    

**Client-Side Issues**:
1.  400: Bad Request, User made an error while creating a valid request
2.  401: Unauthorized, Developer.s key is not allowed to send a request with restricted parameter    
3.  403: Forbidden, Developer.s key has hit its daily/hourly limit
    
**Server-Side Issues:**
1.  500: Internal Server Error, the request caused an error in our systems.
2.  503: Service Unavailable, please contact MapmyIndia
    
## Response Messages (as HTTP response message)
1.  200: Success.    
2.  204: No matches were found for the provided query.    
3.  400: Something’s just not right with the request.    
4.  401: Access Denied.    
5.  403: Services for this key has been suspended due to daily/hourly transactions limit.    
6.  500: Something went wrong.    
7.  503: Maintenance Break

## On Response Parameters
1.  `responseCode`(Long): Response codes of the api.   
2.  `version`(String): Version of the Api.   
3.  `results`(Results): All the details regarding place.   

## Results Response Result Parameters
1.  `trips`(List<Trip>): List of the routes.
    
## Trip Response Result Parameters
1.  `duration`(Long): Duration of the routes    
2.  `length`(Long): Length of the entire trip    
3.  `advice`(List<Advice>): An advice is the instruction for the end user that often appears at critical points along a route    
4.  `pts`(String): List of points to draw a route. To decode pts use the below code:
#### Java
```json  
List polyLine = LineString.fromPolyline(pts,Constants.PRECISION_6).coordinates();
```
#### Kotlin

```json
var polyLine = LineString.fromPolyline(pts, Constants.PRECISION_6).coordinates() as List ; 
```
5. `status`(Long): Status of the route

## Advice Response Result Parameters
1.  `exitNr`(Long): The exit number on roundabout exit, 0 if advice is not on roundabout manoeuvre.    
2.  `iconId` (Long): The numeric id of the icon that represents current advice icon.    
3.  `meters` (Long):  Distance to the advice location from the start point.    
4.  `pt` (Point): point of the location of the advice.    
5.  `seconds` (Long):  Time to reach to the advice location from the start point.    
6.  `text` (String): Description of the advice.    

## Point Response Result Parameters
1.  `latitude`(Double): latitude of the advice position    
2.  `longitude`(Double): longitude of the advice position.

For any queries and support, please contact: 

![Email](https://www.google.com/a/cpanel/mapmyindia.co.in/images/logo.gif?service=google_gsuite) 
Email us at [apisupport@mapmyindia.com](mailto:apisupport@mapmyindia.com)

![](https://www.mapmyindia.com/api/img/icons/stack-overflow.png)
[Stack Overflow](https://stackoverflow.com/questions/tagged/mapmyindia-api)
Ask a question under the mapmyindia-api

![](https://www.mapmyindia.com/api/img/icons/support.png)
[Support](https://www.mapmyindia.com/api/index.php#f_cont)
Need support? contact us!

![](https://www.mapmyindia.com/api/img/icons/blog.png)
[Blog](http://www.mapmyindia.com/blog/)
Read about the latest updates & customer stories


> © Copyright 2019. CE Info Systems Pvt. Ltd. All Rights Reserved. | [Terms & Conditions](http://www.mapmyindia.com/api/terms-&-conditions)
> mapbox-gl-native copyright (c) 2014-2019 Mapbox.
>  Written with [StackEdit](https://stackedit.io/) by MapmyIndia.