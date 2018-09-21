# Welcome to Hongkun Jin Wiki ICP5 page

Name: Hongkun Jin / StudentID 16220459 / ClassID: 20 / TeamID: 13-1

Subteam member Name: John C Goza / ClassID:14 / TeamID: 13-1

---

## ICP-5

* Code Link: [ICP5](https://github.com/MaxGolden/CS5551_Advanced_Software_Engineering/tree/master/ICP5/Source/AS_MainCode)

* Video Link: [ICP5_Video](link)

* YouTube Link: https://youtu.be/V_MHNZaDFog



## 1. Modify the MyMapsActivity class to display user's current location with a marker on the mapalong with coordinate details (lat,long)


### For using Location service

```xml
<resources>
    <string name="app_name">CameraMapsApplication</string>
    <string name="google_maps_key">Google_Map_API_Key</string>
    <string name="title_activity_my_maps">Map</string>
</resources>
```
In Android Studio, I changed the the `google_maps_key` in `strings.xml`  <br>
And the `Manifest.xml` has been set.

```xml
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
    <uses-permission android:name="android.permission.CAMERA" />
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
    <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
    <uses-permission android:name="android.permission.RECORD_AUDIO" />
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
```

Google map service is ready to go.


### Maker part

In this part, I modified the `MyMapsActivity.java`  <br>
* The `onMapReady`
```java
@Override
        public void onMapReady (GoogleMap googleMap){
            mMap = googleMap;
            LatLng UMKC = new LatLng(39.03477389, -94.57705747);
            mMap.addMarker(new MarkerOptions().position(UMKC)
                    .title("Marker in UMKC"));
            mMap.moveCamera(CameraUpdateFactory.newLatLngZoom(UMKC, 12));

        }
```
From above, I changed the maker's location `LatLng`, and the maker title abd zoom option.


![1](https://github.com/MaxGolden/CS5551_Advanced_Software_Engineering/blob/master/ICP5/Documentation/Screenshots/1GoogleMapPage.png)
This is 

### Adding current location dot

```java
private void setUpMap() {
        //set the button for zoom + and -
        mMap.getUiSettings().setZoomControlsEnabled(true);
        mMap.setOnMarkerClickListener(this);
        // Authorization for allowing app to use location
        if (ActivityCompat.checkSelfPermission(this,
                android.Manifest.permission.ACCESS_FINE_LOCATION) != PackageManager.PERMISSION_GRANTED) {
            ActivityCompat.requestPermissions(this, new String[]
                    {android.Manifest.permission.ACCESS_FINE_LOCATION}, LOCATION_PERMISSION_REQUEST_CODE);
            return;
        }
        //Locate my location
        mMap.setMyLocationEnabled(true);
        LocationAvailability locationAvailability =
                LocationServices.FusedLocationApi.getLocationAvailability(mGoogleApiClient);
        if (null != locationAvailability && locationAvailability.isLocationAvailable()) {
            mLastLocation = LocationServices.FusedLocationApi.getLastLocation(mGoogleApiClient);
            if (mLastLocation != null) {
                LatLng currentLocation = new LatLng(mLastLocation.getLatitude(), mLastLocation
                        .getLongitude());
                //add pin to user's location
                mMap.animateCamera(CameraUpdateFactory.newLatLngZoom(currentLocation, 12));
                placeMarkerOnMap(currentLocation);
            }
        }
    }
```
I created the setUpMap for adding the zoom buttons, authorization for using location and also the current location. <br>

### Current Location Maker

```java
protected void placeMarkerOnMap(LatLng location) {
        MarkerOptions markerOptions = new MarkerOptions().position(location);
        String titleStr = getAddress(location); 
        markerOptions.title(titleStr);
        mMap.addMarker(markerOptions);
    }
```
The code is for adding the maker on current location and <br>

* Geocoder Using here

```java
private String getAddress( LatLng Location )  {

        String myaddress = "";
        Geocoder geocoder = new Geocoder( MyMapsActivity.this, Locale.getDefault() );
        try {
            List<Address> addresses = geocoder.getFromLocation(Location.latitude, Location.longitude,1);
            myaddress = addresses.get(0).getAddressLine(0);
        } catch (IOException e) {
            e.printStackTrace();
        }
        return myaddress;
    }
```

The `geocoder.getFromLocation(Location.latitude, Location.longitude,1);` is get the current location latitude and longitude, and then using `getAddressLine(0)` to get the address.

![2](https://github.com/MaxGolden/CS5551_Advanced_Software_Engineering/blob/master/ICP5/Documentation/Screenshots/2Maker.png)
This the current location maker page

---

## All done, thank you, I also explored more about the Google Map using, like place picker. Code not posted, but the pics are at below if you are interested in them.

### Extra- `Place_Picker`

![3](https://github.com/MaxGolden/CS5551_Advanced_Software_Engineering/blob/master/ICP5/Documentation/Screenshots/3search.png)
![4](https://github.com/MaxGolden/CS5551_Advanced_Software_Engineering/blob/master/ICP5/Documentation/Screenshots/4kczoo.png)
![5](https://github.com/MaxGolden/CS5551_Advanced_Software_Engineering/blob/master/ICP5/Documentation/Screenshots/5select.png)
![6](https://github.com/MaxGolden/CS5551_Advanced_Software_Engineering/blob/master/ICP5/Documentation/Screenshots/6Zoomaker.png)

