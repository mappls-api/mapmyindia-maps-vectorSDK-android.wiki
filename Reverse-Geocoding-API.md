
![MapmyIndia APIs](https://www.mapmyindia.com/api/img/mapmyindia-api.png)
# Reverse Geocoding
The Reverse Geocoding API converts geographical coordinates (latitude/longitude) into the closest matching address. It provides real addresses along with nearest popular landmark for any such geo-positions on the map.

Class used for reverse geocoding is MapmyIndiaReverseGeoCode. This class contains the static class Builder. Create the object of the MapmyIndiaReverseGeoCode.Builder class, which contains the method setLocation() which takes the latitude and longitude parameters that you are going to reverse geocode.

#### Java
```java
new MapmyIndiaReverseGeoCode.Builder()
          .setLocation(28,77)
          .build()
          .enqueueCall(new Callback<PlaceResponse>() {
            @Override
            public  void  onResponse(@NonNull Call<PlaceResponse> call,
                                     @NonNull Response<PlaceResponse> response) {
                Timber.e(new Gson().toJson(response.body()));
            }

            @Override
            public  void  onFailure(@NonNull Call<PlaceResponse> call,
                                    @NonNull Throwable t) {
                t.printStackTrace();
            }
        });
```
#### Kotlin
```kotlin
MapmyIndiaReverseGeoCode.Builder<MapmyIndiaReverseGeoCode.Builder<*>>()
                .setLocation(28.0, 77.0)
                .build()
                .enqueueCall(object : Callback<PlaceResponse> {
                    override fun onResponse(call: Call<PlaceResponse>,
                                            response: Response<PlaceResponse>) {
                        Timber.e(Gson().toJson(response.body()))
                    }

                    override fun onFailure(call: Call<PlaceResponse>,
                                           t: Throwable) {
                        t.printStackTrace()
                    }
                })
```
## Request Parameters
1.  `Location` (latitude,longitude): the latitude and longitude of the location for which the address is required.
 
## Response Codes {as HTTP response code}

**Success:**

1.  200: To denote a successful API call.    
2.  204: To denote the API was a success but no results were found.

 **Client-Side Issues:**

1.  400: Bad Request, User made an error while creating a valid request.
2.  401: Unauthorized, Developer’s key is not allowed to send a request with restricted parameters.    
3.  403: Forbidden, Developer’s key has hit its daily/hourly limit.
  
   **Server-Side Issues:**

1.  500: Internal Server Error, the request caused an error in our systems.
2.  503: Service Unavailable, during our maintenance break or server downtimes.
    
## Response Messages (as HTTP response message)
1.  200: Success.
2.  204: No matches were found for the provided query.    
3.  400: Something’s just not right with the request.    
4.  401: Access Denied.    
5.  403: Services for this key has been suspended due to daily/hourly transactions limit.   
6.  500: Something went wrong.    
7.  503: Maintenance Break.

## On Response Parameters
1.  `responseCode`(Long): Response codes of the api.
2.  `version`(String): Version of the Api.    
3.  `places`(List<Place>): All the details regarding place.
    
## Place Response Result Parameters
1.  `houseNumber`(String): the houseNumber of the address/location 
2.  `houseName`(String): houseName of the address/location    
3.  `poi`(String): the point of interest or famous landmark nearby the location    
4.  `street`(String): the street or road of the location    
5.  `subsubLocality`(String): the subSubLocality of the location    
6.  `subLocality`(String): the subLocality of the location    
7.  `locality`(String): the locality of the location    
8.  `village`(String): the village of the location    
9.  `subDistrict`(String): the subDistrict of the location    
10.  `district`(String): the district of the location    
11.  `city`(String): the city of the location  
12.  `state`(String): the state of the location    
13.  `pincode`(String): the pincode of the location    
14.  `formatted`Address(String): the general protocol following address    
15.  `lat`(Double): the latitude for the location.    
16.  `lng`(Double): the longitude for the location.    
17.  `area`(String): the area of the location.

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