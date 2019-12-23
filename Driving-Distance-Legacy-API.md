
![MapmyIndia APIs](https://www.mapmyindia.com/api/img/mapmyindia-api.png)
# Driving Distance API - Legacy
The Driving Distance provides driving distance and estimated time to go from a start point to multiple destination points, based on recommended routes from MapmyIndia Maps and traffic flow conditions.
Class used for Driving Distance is MapmyIndiaDistanceLegacy. This class contains the static class Builder. Create the object of the MapmyIndiaDistanceLegacy.Builder class, which contains the method setCenter() which takes the point parameter which inserts the specified position at the beginning of the coordinates list and the method setCoordinates() which takes the list of coordinates for the direction services.

#### Java
```java
        ArrayList<Point> coordinates=new ArrayList<>();
        coordinates.add(Point.fromLngLat(77.25,28.9231));

        new MapmyIndiaDistanceLegacy.Builder()
          .setCenter(Point.fromLngLat(77.23,28.1231))
          .setCoordinates(coordinates)
          .build()
          .enqueueCall(new Callback<LegacyDistanceResponse>() {
            @Override
            public  void  onResponse(@NonNull Call<LegacyDistanceResponse> call,
                                     @NonNull Response<LegacyDistanceResponse> response) {
                Timber.e(new Gson().toJson(response.body()));
            }

            @Override
            public  void  onFailure(@NonNull Call<LegacyDistanceResponse> call,
                                    @NonNull Throwable t) {
                t.printStackTrace(); }
        });
```
#### Kotlin
```kotlin
         ArrayList<Point> coordinates=new ArrayList<>();

        coordinates.add(Point.fromLngLat(77.25,28.9231));

        new MapmyIndiaDistanceLegacy.Builder()
          .setCenter(Point.fromLngLat(77.23,28.1231))
          .setCoordinates(coordinates)
          .build()
          .enqueueCall(new Callback<LegacyDistanceResponse>() {
            @Override
            public  void  onResponse(@NonNull Call<LegacyDistanceResponse> call,
                                     @NonNull Response<LegacyDistanceResponse> response) {
                Timber.e(new Gson().toJson(response.body()));
            }

            @Override
            public  void  onFailure(@NonNull Call<LegacyDistanceResponse> call,
                                    @NonNull Throwable t) {
                t.printStackTrace(); }
        });
```
## Request Parameters
1.  `Center` (Point): Inserts the specified position at the beginning of the coordinates list. If you've set other coordinates previously with setCoordinates() those elements are kept and their index will be moved up by one (the coordinates are moved to the right).    
2.  `Coordinates`(List<Point>): List of Point giving origin and destination(s) coordinates.    
3.  `RouteType`(Integer): Optionally set the routeType of returned turn-by-turn text instructions. The default is {@code en} for English.    
4.  `Vehicle Type`(Integer): taxi or passenger
5.  `With Traffic`(Boolean):true of false    
6.  `Avoid`(boolean avoidHighway, boolean avoidUnPavedRoads, boolean avoidFerries, boolean avoidTollRoads) :

## Response Codes {as HTTP response code}

**Success:**

1.  200: To denote a successful API call.    
2.  204: To denote the API was a success but no results were found

**Client-Side Issues**:

1.  400: Bad Request, User made an error while creating a valid request   
2.  401: Unauthorized, Developer’s key is not allowed to send a request with restricted parameters    
3.  403: Forbidden, Developer’s key has hit its daily/hourly limit
    
**Server-Side Issues:**

1.  500: Internal Server Error, the request caused an error in our systems.  
2.  503: Service Unavailable, please contact MapmyIndia
    

## Response Messages (as HTTP response message)
1.  200: Success.    
2.  204: No matches we.re found for the provided query.    
3.  400: Something.s just not right with the request.    
4.  401: Access Denied.    
5.  403: Services for this key has been suspended due to daily/hourly transactions limit.    
6.  500: Something went wrong.    
7.  503: Maintenance Break    

## On Response Parameters
1.  `response`Code(Long): Response codes of the api.  
2.  `version`(String): Version of the Api.   
3.  `results`(List<Distance>): List of the distances.

## Distance Response Result Parameters
1.  `duration`(Long): Duration for source to source
2.  `length`(Long): Length between two source    
3.  `status`(Long): Status of this route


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
