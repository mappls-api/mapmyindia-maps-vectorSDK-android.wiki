
![MapmyIndia APIs](https://www.mapmyindia.com/api/img/mapmyindia-api.png)
# Driving Distance Matrix API
The Driving Distance provides driving distance and estimated time to go from a start point to multiple destination points, based on recommended routes from MapmyIndia Maps and traffic flow conditions.

Class used for Driving Distance is MapmyIndiaDistanceMatrix. This class contains the static class Builder. Create the object of the MapmyIndiaDistanceMatrix.Builder class, which contains the method setCenter() which takes the point parameter which inserts the specified position at the beginning of the coordinates list and the method setCoordinates() which takes the list of coordinates for the direction services.

#### Java
```java
  ArrayList<Point> coordinates=new ArrayList<>();

        coordinates.add(Point.fromLngLat(80.502113, 8.916787));

        coordinates.add(Point.fromLngLat(28.5505073, 77.2689367));

        MapmyIndiaDistanceMatrix.builder()
          .clientAppName("APP")
          .profile(DirectionsCriteria.PROFILE_DRIVING)
          .resource(DirectionsCriteria.RESOURCE_DISTANCE)
          .coordinates(coordinates)
          .build()
          .enqueueCall(new Callback<DistanceResponse>() {
            @Override
            public void onResponse(@NonNull Call<DistanceResponse> call,
                                   @NonNull Response<DistanceResponse> response) {
                Timber.e(new Gson().toJson(response.body()));
            }

            @Override
            public void onFailure(@NonNull Call<DistanceResponse> call,
                                  @NonNull Throwable t) {
                t.printStackTrace();

            }
        });
```
#### Kotlin
```kotlin
        val coordinates = ArrayList<Point>()

        coordinates.add(Point.fromLngLat(80.502113, 8.916787))

        coordinates.add(Point.fromLngLat(28.5505073, 77.2689367))

        MapmyIndiaDistanceMatrix.builder()
                .clientAppName("APP")
                .profile(DirectionsCriteria.PROFILE_DRIVING)
                .resource(DirectionsCriteria.RESOURCE_DISTANCE)
                .coordinates(coordinates)
                .build()
                .enqueueCall(object : Callback<DistanceResponse> {
                    override fun onResponse(call: Call<DistanceResponse>,
                                            response: Response<DistanceResponse>) {
                        Timber.e(Gson().toJson(response.body()))
                    }

                    override fun onFailure(call: Call<DistanceResponse>,
                                           t: Throwable) {
                        t.printStackTrace()

                    }
                })
```
## Request Parameters
1.  `Coordinates`(List<Point>): A List full of {@link Point}s which define the points to perform the matrix first location being center location.    
2.  `Profile` (String) : DirectionsCriteria.PROFILE_DRIVING_TRAFFIC or DirectionsCriteria.PROFILE_DRIVING.
    
## Response Codes {as HTTP response code}

**Success:**

1.  200: To denote a successful API call.    
2.  204: To denote the API was a success but no results were found.
    

**Client-Side Issues:**

1.  400: Bad Request, User made an error while creating a valid request    
2.  401: Unauthorized, Developer’s key is not allowed to send a request with restricted parameters    
3.  403: Forbidden, Developer’s key has hit its daily/hourly limit
    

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
1.  `responseCode`(Long): Response codes of the api.    
2.  `version`(String): Version of the Api.    
3.  `results`(DistanceResults): Array of results, each consisting of the following parameters

## Distance Response Result Parameters
1.  `code` : if the request was successful, code is ok.    
2.  `durations`(List<Double[]>):  Duration in seconds for source to source (default 0), 1st, 2nd, 3rd secondary locations... from source.
    

`distances`(List<Double[]>):  Distance in meters for source to source (default 0), 1st, 2nd, 3rd secondary locations... from source.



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
