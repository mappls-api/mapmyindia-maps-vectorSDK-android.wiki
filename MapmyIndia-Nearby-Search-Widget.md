

![MapmyIndia APIs](https://www.mapmyindia.com/api/img/mapmyindia-api.png)  
  

# MapmyIndia Nearby Search Widget

## [Introduction](#Introduction)

The MapmyIndia Nearby Widget makes it easy to integrate the functionality to search nearby POIs for selected categories in your android application.. The Nearby Search widget provided as a means to enable radially search for Nearby Places on MapmyIndia Maps.

The widget offers the following basic functionalities:

- Ability to search for nearby places directly with MapmyIndia Maps visual interface.

- A single method to initiate nearby search across all categories of places available on MapmyIndia.

- Ability to get information from MapmyIndia Nearby Search widget through a callback.

This can be done by following simple steps.

## Step 1 :-  [Setup your Project](#Setup-your-Project)	

Follow these steps to add the widget to your project –	

-   Create a new project in Android Studio	
- Add MapmyIndia repository in your project level build.gradle	
~~~groovy	
 allprojects {  	
    repositories {  	
    	
        maven {  	
            url 'https://maven.mapmyindia.com/repository/mapmyindia/' 	
        }  	
    }  	
}	
~~~	
#### [Dependencies](#Dependencies)

- Add below dependency in your app-level build.gradle	
~~~groovy	
   implementation 'com.mapmyindia.sdk:nearby-ui:0.1.0'
~~~	

## Step 2 :-  [Adding Credentials](#Adding-Credentials)

Add your API keys to the SDK (in your application's onCreate() or before using map)

#### Java	
```java	
MapmyIndiaAccountManager.getInstance().setRestAPIKey(getRestAPIKey());  	
MapmyIndiaAccountManager.getInstance().setMapSDKKey(getMapSDKKey());  		
MapmyIndiaAccountManager.getInstance().setAtlasClientId(getAtlasClientId());  	
MapmyIndiaAccountManager.getInstance().setAtlasClientSecret(getAtlasClientSecret());  	
MapmyIndia.getInstance(applicationContext);
```	
#### Kotlin	
```kotlin	
MapmyIndiaAccountManager.getInstance().restAPIKey = getRestAPIKey()  	
MapmyIndiaAccountManager.getInstance().mapSDKKey = getMapSDKKey()  		
MapmyIndiaAccountManager.getInstance().atlasClientId = getAtlasClientId()  	
MapmyIndiaAccountManager.getInstance().atlasClientSecret = getAtlasClientSecret()	
MapmyIndia.getInstance(applicationContext)
```	

  
## Step 3 :-  [Launching Nearby Widget](#Launching-Nearby-Widget)

There are two ways to implement  `Nearby Search`  widget:

-   Using `MapmyIndiaNearbyFragment`
-   Using  `MapmyIndiaNearbyActivity`

### MapmyIndiaNearbyFragment
Add MapmyIndiaNearbyFragment in your activity:

#### java
~~~java
MapmyIndiaNearbyFragment nearbyFragment = MapmyIndiaNearbyFragment.newInstance();

getSupportFragmentManager().beginTransaction().add(R.id.fragment_container, nearbyFragment, MapmyIndiaNearbyFragment.class.getSimpleName())  
        .commit();

                            //OR
MapmyIndiaNearbyFragment nearbyFragment = MapmyIndiaNearbyFragment.newInstance(nearbyOptions);
nearbyFragment.setCategoryList(categories);
getSupportFragmentManager().beginTransaction().add(R.id.fragment_container, nearbyFragment, MapmyIndiaNearbyFragment.class.getSimpleName())  
        .commit();  
~~~

#### Kotlin
~~~kotlin
val nearbyFragment: MapmyIndiaNearbyFragment= MapmyIndiaNearbyFragment.newInstance(nearbyOptions)
nearbyFragment.setCategoryList(categories)
supportFragmentManager.beginTransaction().add(R.id.fragment_container, nearbyFragment, MapmyIndiaNearbyFragment::class.java.simpleName)  
        .commit()
                               
                               //OR
val nearbyFragment: MapmyIndiaNearbyFragment= MapmyIndiaNearbyFragment.newInstance()
supportFragmentManager.beginTransaction().add(R.id.fragment_container, nearbyFragment, MapmyIndiaNearbyFragment::class.java.simpleName)  
        .commit()
~~~
You can use `NearbyOption` to set the following properties:  
1. `radius(Integer)`: provides the range of distance to search over(default: 1000, min: 500, max: 10000)  
2. `sortBy(String)`: provides configured sorting operations for the client on cloud.**Below are the available sorts:**  
	 -   **NearbyCriteria.DISTANCE_ASCENDING**  
	 -  **NearbyCriteria.DISTANCE_DESCENDING** will sort the data on distance basis.  
   -   **NearbyCriteria.NAME_ASCENDING**  
	 -   **NearbyCriteria.NAME_DESCENDING** will sort the data on alphabetically basis.  
3. `searchBy(String)`: provides configurable search operations for the client on cloud. **Below are the available sorts:​**  
	 - **NearbyCriteria.DISTANCE**  
	 - **NearbyCriteria.IMPORTANCE** - will search data in order of prominence of the place.  
4. `bounds(String)`: Allows the developer to send in map bounds to provide a nearby search within the bounds.   
    {e.g. (bounds("28.56812,77.240519;28.532790,77.290854"))  
5. `pod(String)`: it takes in the place type code which helps in restricting the results to certain chosen type. Access to this parameter is controlled from the backend. This parameter if provided will override any values provided in `keywords` request param.  
 **Below mentioned are the codes for the pod**  
	 - NearbyCriteria.POD_SUB_LOCALITY  
   - NearbyCriteria.POD_LOCALITY  
   - NearbyCriteria.POD_CITY  
   - NearbyCriteria.POD_STATE
6. `filter(String)`: This parameter helps you get a specific type of EV charging Station  
   - `filter` = model:(string);brandId:(string);plugType:(string)  
7. `richData(Boolean)`:  Rich Data related to POI  
8. `userName(String)`: Use to set the user name  
  
You can set List of `CategoryCode` with following constructor parameters:  
1. `category (String)`: Name of the category that display on a view   
2. `icon(Integer)`: To show icon of category  
3. `categoryCode (List<String>)`: List of category codes  
4. `markerIcon (Integer)`: Marker icon to display on a map  

To get the selected nearby place use IMapmyIndiaNearbyCallback interface:
#### Java
~~~java
nearbyFragment.setMapmyIndiaNearbyCallback(new IMapmyIndiaNearbyCallback() {  
    @Override  
    public void getNearbyCallback(NearbyAtlasResult nearbyAtlasResult) {  
       // Select place
    }    
});
~~~
#### Kotlin
~~~kotlin
nearbyFragment.setMapmyIndiaNearbyCallback(object : IMapmyIndiaNearbyCallback {  
    override fun getNearbyCallback(nearbyCallback: NearbyAtlasResult) {  
        //Select place  
    }  
})
~~~

### MapmyIndiaNearbyActivity
Add MapmyIndiaNearbyActivity in your activity:  
####  java  
~~~java  
 Intent intent = new MapmyIndiaNearbyWidget.IntentBuilder().nearbyOptions(nearbyOptions).setCategoryList(categoryList).build(this);   
 startActivityForResult(intent, 101);  
~~~  
  
####  Kotlin  
  
~~~kotlin  
val intent = MapmyIndiaNearbyWidget.IntentBuilder().nearbyOptions(nearbyOptions).setCategoryList(categoryList).build(this)   
startActivityForResult(intent, 101)  
~~~  
  
To get the selected POI:  
####  java  
  
~~~java  
@Override protected void onActivityResult(int requestCode, int resultCode, @Nullable Intent data) {    
       super.onActivityResult(requestCode, resultCode, data);    
       if (requestCode == 101 && resultCode == RESULT_OK) {    
        NearbyAtlasResult result = MapmyIndiaNearbyWidget.getNearbyResponse(data);    
} }  
~~~  
  
####  Kotlin  
  
~~~kotlin  
override fun onActivityResult(requestCode: Int, resultCode: Int, data: Intent?) {    
      super.onActivityResult(requestCode, resultCode, data)    
      if(requestCode == 101 && resultCode == Activity.RESULT_OK) {    
            val place: NearbyAtlasResult? = MapmyIndiaNearbyWidget.getNearbyResponse(data!!)              
} }  
~~~  
  
![Email](https://www.google.com/a/cpanel/mapmyindia.co.in/images/logo.gif?service=google_gsuite)   
  
Email us at [apisupport@mapmyindia.com](mailto:apisupport@mapmyindia.com)  
  
​  
  
![](https://www.mapmyindia.com/api/img/icons/stack-overflow.png)  
  
[Stack  Overflow](https://stackoverflow.com/questions/tagged/mapmyindia-api)  
  
Ask a question under the mapmyindia-api  
  
​  
  
![](https://www.mapmyindia.com/api/img/icons/support.png)  
  
[Support](https://www.mapmyindia.com/api/index.php#f_cont)  
  
Need support? contact us!  
  
​  
  
![](https://www.mapmyindia.com/api/img/icons/blog.png)  
  
[Blog](http://www.mapmyindia.com/blog/)  
  
Read about the latest updates & customer stories  
  
​  
  
​  
  
>  ©  Copyright  2021.  CE  Info  Systems  Pvt.  Ltd.  All  Rights  Reserved.  |  [Terms  &  Conditions](http://www.mapmyindia.com/api/terms-&-conditions).
