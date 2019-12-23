
![MapmyIndia APIs](https://www.mapmyindia.com/api/img/mapmyindia-api.png)
# Geocoding

The Geocoding API converts real addresses into these geographic coordinates (latitude/longitude) to be placed on a map, be it for any street, area, postal code, POI or a house number etc.

Class used for geocoding is MapmyIndiaGeoCoding. This class contains the static class Builder. Create the object of the MapmyIndiaGeocoding.Builder class, which contains the method setAddress() which takes the address parameter that we want to geocode.

#### Java
```java
new MapmyIndiaGeoCoding.Builder()
          .setAddress("ballia")
          .setItemCount(10)
          .build()
          .enqueueCall(new Callback<GeoCodeResponse>() {
            @Override
            public  void  onResponse(@NonNull Call<GeoCodeResponse> call,
                                     @NonNull Response<GeoCodeResponse> response) {
                //get results by calling response.body().getResults()  
                Timber.e(new Gson().toJson(response.body()));
            }

            @Override
            public  void  onFailure(@NonNull Call<GeoCodeResponse> call,
                                    @NonNull Throwable t) {
                t.printStackTrace();
            }
        });
```
#### Kotlin
 ```kotlin 
MapmyIndiaGeoCoding.Builder<MapmyIndiaGeoCoding.Builder<*>>()
                .setAddress("ballia")
                .setItemCount(10)
                .build()
                .enqueueCall(object : Callback<GeoCodeResponse> {
                    override fun onResponse(call: Call<GeoCodeResponse>,
                                            response: Response<GeoCodeResponse>) {
                        //get results by calling response.body().getResults()
                        Timber.e(Gson().toJson(response.body()))
                    }

                    override fun onFailure(call: Call<GeoCodeResponse>,
                                           t: Throwable) {
                        t.printStackTrace()
                    }
                })
```
## Request Parameters
1.  address(string) : address to be geocoded e.g. 237 Okhla industrial estate phase 3 new delhi, delhi 110020.
2.  itemCount (integer): parameter can be set to get maximum number of result items from the API (default: 1).
    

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
5.  403: Services for this key has been suspended due to daily/hourly transactions limit
6. 500: Something went wrong.
7. 503: Maintenance Break.

## On Response Parameters
1.  GeoCodeResponse(List<GeoCode>): All the details regarding place.

## GeoCode Response Result Parameters
1.  `houseNumber`(string): the houseNumber of the address/location 
2.  `houseName`(string): houseName of the address/location
3.  `poi`(string): the point of interest or famous landmark nearby the location    
4.  `street`(string): the street or road of the location   
5.  `subsubLocality`(string): the subSubLocality of the location    
6.  `subLocality`(string): the subLocality of the location    
7.  `locality`(string): the locality of the location    
8.  `village`(string): the village of the location   
9.  `subDistrict`(string): the subDistrict of the location    
10.  `district`(string): the district of the location  
11.  `city`(string): the city of the location   
12.  state(string): the state of the location   
13.  `pincode`(string): the pincode of the location 
14.  `formatted`Address(string): the general protocol following address  
15.  `eloc`(string): eloc of the particular location    
16.  `latitude`(double): the latitude for the location.    
17.  `longitude`(double): the longitude for the location.   
18.  `geocodeLevel`(string): the best matched address component.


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
