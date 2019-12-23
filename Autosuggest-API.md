
![MapmyIndia APIs](https://www.mapmyindia.com/api/img/mapmyindia-api.png)
# Autosuggest
The Autosuggest helps users to complete queries faster by adding intelligent search capabilities to your iOS mobile app. It takes a human readable query such as place name, address or eLoc and returns a list of results. 

Class used for auto suggest search is MapmyIndiaAutosuggest. This class contains the static class Builder. Create the object of the **MapmyIndiaAutoSuggest**. **Builder** class, which contains the metThod setQuery() which takes the query parameter to get the autosuggest search.

#### Java
```java
new MapmyIndiaAutoSuggest.Builder<>()
          .setLocation(28, 77)
          .setQuery("mmi000")
          .build()
          .enqueueCall(new Callback<AutoSuggestAtlasResponse>() {
              @Override
              public void onResponse(@NonNull Call<AutoSuggestAtlasResponse> call, 
                                     @NonNull Response<AutoSuggestAtlasResponse> response) {
                  Timber.e(new Gson().toJson(response.body()));
              }

              @Override
              public void onFailure(@NonNull Call<AutoSuggestAtlasResponse> call, 
                                    @NonNull Throwable t) {
                  t.printStackTrace();
              }
          });
```

#### Kotlin
```kotlin
MapmyIndiaAutoSuggest.Builder<MapmyIndiaAutoSuggest.Builder<*>>()
                .setLocation(28.0, 77.0)
                .setQuery("mmi000")
                .build()
                .enqueueCall(object : Callback<AutoSuggestAtlasResponse> {
                    override fun onResponse(call: Call<AutoSuggestAtlasResponse>,
                                            response: Response<AutoSuggestAtlasResponse>) {
                        Timber.e(Gson().toJson(response.body()))
                    }

                    override fun onFailure(call: Call<AutoSuggestAtlasResponse>,
                                           t: Throwable) {
                        t.printStackTrace()
                    }
                })
```
## Request Parameters
##### Please Note: The Restricted parameters are also optional.
#### Mandatory Parameters:
1.  `query`  (String) e.g. Shoes, Coffee, Versace, Gucci, H&M, Adidas, Starbucks, B130 {POI, House Number, keyword, tag}

#### Optional Parameters:

1.  `Location`(Double,Double):
2.  `zoom` (double) = takes the zoom level of the current scope of the map (min: 4, max: 18).
3. 3.  `tokenizeAddress` = provides the different address attributes in a structured object.
4.  `pod` (string) = it takes in the place type code which helps in restricting the results to certain chosen type.**Below mentioned are the codes for the pod**
 	- AutoSuggestCriteria.POD_SUB_LOCALITY
	- AutoSuggestCriteria.POD_LOCALITY
	- AutoSuggestCriteria.POD_CITY
	- AutoSuggestCriteria.POD_VILLAGE
	-  AutoSuggestCriteria.POD_SUB_DISTRICT
	- AutoSuggestCriteria.POD_DISTRICT
    - AutoSuggestCriteria.POD_STATE
    - AutoSuggestCriteria.POD_SUB_SUB_LOCALITY
5.  `filter` = this parameter helps you restrict the result either by mentioning a bounded area or to certain eloc (6 digit code to any poi, locality, city, etc.), below mentioned are the both types:
	- `filter` = bounds: lat1, lng1; lat2, lng2 (latitude, longitude) {e.g. filter=bounds: 28.598882, 77.212407; 28.467375, 77.353513}  
	- `filter` = cop: {eloc} (string) {e.g. filter=cop:YMCZ0J}
    
## Response Codes {as HTTP response code}

**Success:**
1.  200: To denote a successful API call.
2.  204: To denote the API was a success but no results we.re found.
#### **Client-Side Issues:**
1.  400: Bad Request, User made an error while creating a valid request
2.  401: Unauthorized, Developer.s key is not allowed to send a request with restricted parameters
3.  403: Forbidden, Developer.s key has hit its daily/hourly limit
 
 #### **Server-Side Issues:**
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
1.  `suggestedLocations`(ArrayList<ELocation>): A List of the suggested location
2.  `userAddedLocations`(ArrayList<ELocation): List of user added locations   
3.  `suggestedSearches`(ArrayList<SuggestedSearchAtlas>): List of suggestion related to your search.

## ELocation Response Result Parameters
1.  `poiId`(String): Place Id of the location 6-char alphanumeric.
2.  `placeAddress`(String): Address of the location.
3.  `latitude`(String): Latitude of the location.
4.  `longitude`(String): longitude of the location.    
5.  `type`(String): type of location POI or Country or City    
6.  `placeName`(String): Name of the location.   
7.  `user`(String): Name of the user who add the place
8. `index`(Integer): the order where this result should be placed

 ## Suggested Search Atlas Response Result Parameters
1.  `keyword` (string): what the user typed in.    
2.  `Identifier` (string): what did the API use for it to qualify it as a suggested search request   
3.  `location` (string): the name of the location to which the nearby will run in context to.
4.  `hyperlink` (string): the ready-made link for the nearby API pre-initialized with all default parameters and location with code to search for.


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
