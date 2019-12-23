
![MapmyIndia APIs](https://www.mapmyindia.com/api/img/mapmyindia-api.png)
# Routing API
Routing and displaying driving directions on map, including instructions for navigation, distance to destination, traffic etc. are few of the most important parts of developing a map based application. This REST API calculates driving routes between specified locations including via points based on route calculation type(optimal or shortest). Supported region (countries) are India, Sri Lanka, Nepal, Bangladesh & Bhutan.

Class used for Routing is MapmyIndiaDirections. This class contains the static class Builder. Create the object of the MapmyIndiaDirections.Builder class, which contains the method origin() takes the origin point and the method destination() takes the destination point.

#### Java
```java
 MapmyIndiaDirections.builder()
          .origin(Point.fromLngLat(77f,28f))
          .destination(Point.fromLngLat(77.23,28.1231))
          .profile(DirectionsCriteria.PROFILE_DRIVING)
          .resource(DirectionsCriteria.RESOURCE_ROUTE)
          .steps(true)
          .build()
          .enqueueCall(new Callback<DirectionsResponse>() {
              @Override
              public  void  onResponse(@NonNull Call<DirectionsResponse> call,
                                       @NonNull Response<DirectionsResponse> response) {
                  Timber.e(new Gson().toJson(response.body()));
              }

              @Override
              public  void  onFailure(@NonNull Call<DirectionsResponse> call,
                                      @NonNull Throwable t) {
                  t.printStackTrace();
              }
          });
```
#### Kotlin
```kotlin
MapmyIndiaDirections.builder()
                .origin(Point.fromLngLat(77.0, 28.0))
                .destination(Point.fromLngLat(77.23, 28.1231))
                .profile(DirectionsCriteria.PROFILE_DRIVING)
                .resource(DirectionsCriteria.RESOURCE_ROUTE)
                .steps(true)
                .build()
                .enqueueCall(object : Callback<DirectionsResponse> {
                    override fun onResponse(call: Call<DirectionsResponse>,
                                            response: Response<DirectionsResponse>) {
                        Timber.e(Gson().toJson(response.body()))
                    }

                    override fun onFailure(call: Call<DirectionsResponse>,
                                           t: Throwable) {
                        t.printStackTrace()
                    }
                })
```
## Request Parameters
1.  Origin (Point):    
2.  Destination(Point):   
3.  Profile(String):DirectionsCriteria.PROFILE_DRIVING_TRAFFIC or DirectionsCriteria.PROFILE_DRIVING    
4.  Add Waypoint(Point):  
5.  Alternatives(Boolean):    
6. 
## Response Codes {as HTTP response code}

**Success:**

1.  200: To denote a successful API call.  
2.  204: To denote the API was a success but no results were found.
    

**Client-Side Issues:**

1.  400: Bad Request, User made an error while creating a valid request    
2.  401: Unauthorized, Developer.s key is not allowed to send a request with restricted parameters    
3.  403: Forbidden, Developer.s key has hit its daily/hourly limit
    
**Server-Side Issues:**

1.  500: Internal Server Error, the request caused an error in our systems.  
2.  503: Service Unavailable, please contact MapmyIndia

## Response Messages (as HTTP response message)
1.  200: To denote a successful API call.   
2.  204: DB Connection error. 
3.  400: Bad Request, User made an error while creating a valid request.    
4.  401: Unauthorized, Developer’s key is not allowed to send a request.    
5.  403: Forbidden, Developer’s key has hit its daily/hourly limit or IP or domain not white-listed.   
6.  404: HTTP not found    
7.  412: Precondition Failed, i.e. Mandatory parameter is missing    
8.  500: Internal Server Error, the request caused an error in our systems.   
9.  503: Service Unavailable, during our maintenance break or server down-times.
 
## On Response Parameters
1.  `code`(Long): Response codes of the api. 
2.  `message` (String) : A string containing the message API Directions response with an error occurred.  
3.  `routes` (Array): An array of route objects, each having potentially multiple via points.  
4.  `waypoints` (Results): Array of Waypoint objects representing all waypoints in order.

## Routes Array List Parameters
1.  `geometry` (List): returns the whole geometry of the route as per given parameter ‘geometries’ default is encoded ‘polyline’ with 5 digit accuracy for positional coordinates.  
2.  `legs` (List<RouteLeg>): The legs between the given waypoints, representing an array of routes between two waypoints.
   
## Legs Array List Parameters
1.  `Steps` (List<LegStep>) : Return route steps for each route leg depending upon steps parameter.  

## Steps Array List Parameters
1.  `textInstruction`(String)  : a text Instructions string  
2.  `distance` (Double)  : The distance of travel to the subsequent step, in float meters    
3.  `duration` (Double)  : The estimated travel time, in float number of seconds    
4.  `geometry`(String)  : The un-simplified geometry of the route segment, depends on the given geometries parameter.    
5.  `weight`(Double)  : Parameter for internal use only.    
6.  `name`(String)  : The name of the way along which travel proceeds.    
7.  `ref`(String)  : Highway numbers for the way, if available.
8.  `mode`(String)  : signifies the mode of transportation; driving as default.    
9.  `Maneuver` (StepManeuver)  : A StepManeuver object representing a maneuver
    - `location` : A [longitude, latitude] pair describing the location of the turn.
    - `bearing_before` : The clockwise angle from true north to the direction of travel immediately before the maneuver.
    
    - `bearing_after` : The clockwise angle from true north to the direction of travel immediately after the maneuver.
    
    - `modifier` : An optional string indicating the direction change of the maneuver. To see the complete list of modifiers, please see [article](https://github.com/kunalbharti/mapmyindia-rest-api-beta/wiki/modifiers) in wiki.
    -   `type` : A string indicating the type of maneuver. New identifiers might be introduced without API change. Types unknown to the client should be handled like the ‘turn’ type, the existence of correct modifier values is guaranteed.
    

10.  `rotaryName`(String)  : String with the rotary name.
    
11.  `rotaryPronunciation` (Sting) : String in IPA with the rotary name's pronunciation.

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