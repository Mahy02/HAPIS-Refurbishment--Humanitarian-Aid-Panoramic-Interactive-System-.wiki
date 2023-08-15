# What is a KML?

<br>

Keyhole Markup Language (KML) is a file format used to display geographic data in an Earth browser such as Google Earth. You can create KML files to pinpoint locations, add image overlays, expose rich data in new ways.

It is a very important aspect in our project as we use it to send data to the Liquid Galaxy to view our Project logos as image overlay, or add placemarks for certain POI “point of interest”, show a balloon on the LG where it can include 3D models, text descriptions, images, polygons and many more. You could also use it for certain functionalities such as touring and orbiting and customizing them as you want.
Each location has an associated longitude and latitude, and view-specific data such as heading, altitude and tilt can be provided to define the “Look At” or “Camera view” for geospatial data  

You can refer to the [documentation](https://developers.google.com/kml/documentation), if you want to dive deeper to KMLs and make the user enjoy a unique experience using your app!! 

This is an example of a simple basic KML file to show you an idea of how it looks like:

```
<?xml version="1.0" encoding="UTF-8"?>
<kml xmlns="http://www.opengis.net/kml/2.2">
  <Placemark>
    <name>Simple placemark</name>
    <description>Attached to the ground. Intelligently places itself 
       at the height of the underlying terrain.</description>
    <Point>
      <coordinates>-122.0822035425683,37.42228990140251,0</coordinates>
    </Point>
  </Placemark>
</kml>
```

This is how you create a simple placemark, and if you are wondering what placemark it is, its right over Google’s Building 41 where they developed Google earth !!

Of course, this is just a simple example, you can definitely do magnificent things with playing with KML files!

