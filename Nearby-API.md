
![MapmyIndia APIs](https://www.mapmyindia.com/api/img/mapmyindia-api.png)
# Nearby
Nearby search, enables you to add discovery and search of nearby POIs by searching for a generic keyword used to describe a category of places or via the unique code assigned to that category.

Class used for search nearby places is MapmyIndiaNearby. This class contains the static class Builder. Create the object of the MapmyIndiaNearby.Builder class, which contains the method setLocation() which takes the latitude and longitude parameters around which you want to see nearby places, and another method setKeyword() which takes keyword parameter for category.

#### Java
```java  
new MapmyIndiaNearby.Builder()
          .setKeyword("Parking")
          .setLocation(28,77)
          .build()
          .enqueueCall(new Callback<NearbyAtlasResponse>() {
              @Override
              public  void  onResponse(@NonNull Call<NearbyAtlasResponse> call,
                                       @NonNull Response<NearbyAtlasResponse> response) {
                  Timber.e(new Gson().toJson(response.body()));
              }

              @Override
              public  void  onFailure(@NonNull Call<NearbyAtlasResponse> call,
                                      @NonNull Throwable t) {
                  t.printStackTrace();
              }
          });
```
#### Kotlin
```kotlin
MapmyIndiaNearby.Builder<MapmyIndiaNearby.Builder<*>>()
                .setKeyword("Parking")
                .setLocation(28.0, 77.0)
                .build()
                .enqueueCall(object : Callback<NearbyAtlasResponse> {
                    override fun onResponse(call: Call<NearbyAtlasResponse>,
                                            response: Response<NearbyAtlasResponse>) {
                        Timber.e(Gson().toJson(response.body()))
                    }

                    override fun onFailure(call: Call<NearbyAtlasResponse>,
                                           t: Throwable) {
                        t.printStackTrace()
                    }
                })
```
## Request Parameters
##### Please Note: The Restricted parameters are also optional.
#### Mandatory Parameters:

1.  `keywords` (string) e.g. FODCOF, Shoes, Coffee, Versace, Gucci, H&M, Adidas, Starbucks, B130 {POI, House Number, keyword, tag}    
2.  `refLocation` {latitude [double],longitude[double]}: Provides the location around which the search will be performed. e.g. refLocation=28.454,77.435

#### Optional Parameters:
1.  `page` (integer): provides number of the page to provide results from.   
2.  `sort` (string): provides configured sorting operations for the client on cloud.  Below are the available sorts:  
 -  **NearbyCriteria.DISTANCE_ASCENDING
   NearbyCriteria.DISTANCE_DESCENDING**
  will sort data in order of distance from the passed location (default).     
 - **NearbyCriteria.NAME_ASCENDING**
  **NearbyCriteria.NAME_DESCENDING**
   will sort the data on alphabetically bases.
3.  `radius` (integer): provides the range of distance to search over (default: 1000, min: 500, max: 10000).
4.  `bounds` (x1,y1;x2,y2): Allows the developer to send in map bounds to provide a nearby search of the geobounds. where x1,y1 are the lat lng of.

## Response Codes {as HTTP response code}
**Success:**

1.  200: To denote a successful API call.
2.  204: To denote the API was a success but no results were found.

**Client-Side Issues:**

1.  400: Bad Request, User made an error while creating a valid reques  
2.  401: Unauthorized, Developer’s key is not allowed to send a request with restricted parameters    
3.  403: Forbidden, Developer.s key has hit its daily/hourly limit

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
1.  `suggestedLocations`(ArrayList<NearbyAtlasResult>): List of nearby places
    

## NearbyAtlasResult Response Result Parameters
1.  `avgRating`(Double): Average rating of the location
2.  `distance`(Integer): provides the distance from the provided location bias in meters.    
3.  `eLoc`(String): Place Id of the location 6-char alphanumeric.    
4.  `entryLatitude`(Double): latitude of the entrance of the location. 
5.  `entryLongitude`(Double): longitude of the entrance of the location. 
6.  `keywords`( ArrayList<String>): provides an array of matched keywords or codes.    
7.  `latitude`(Double): Latitude of the location.  
8.  `longitude`(Double): longitude of the location.    
9.  `placeAddress`(String): Address of the location.    
10.  `placeImage`(String): Image of the location.   
11.  `placeName`(String): Name of the location.    
12.  `type`(String): Type of location POI or Country or City.    
13.  `totalReviews`(Integer): Total number of reviews of the location.    
14.  `addedByUserName`(String): User name of the user who add the location.    
15.  `mobileNo`(String): Mobile number for contact    
16.  `landlineNo`(String): Email for contact.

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