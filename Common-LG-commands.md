# LG Common Commands

<br>

In this section, I wanted to gather all the common LG commands that are used in every Liquid Galaxy project.

<br>

### Relaunch Command

You can implement a “for loop” for the amount of screen number you have (i.e: 3) then execute:

```bash
"'/home/$user/bin/lg-relaunch' > /home/$user/log.txt"
```

Then execute :

```bash
"""RELAUNCH_CMD="\\
if [ -f /etc/init/lxdm.conf ]; then
  export SERVICE=lxdm
elif [ -f /etc/init/lightdm.conf ]; then
  export SERVICE=lightdm
else
  exit 1
fi
if  [[ \\\$(service \\\$SERVICE status) =~ 'stop' ]]; then
  echo $pw | sudo -S service \\\${SERVICE} start
else
  echo $pw | sudo -S service \\\${SERVICE} restart
fi
" && sshpass -p $pw ssh -x -t lg@lg$i "\$RELAUNCH_CMD\"""
```

Where you can change $user with the username of the LG machine, and $pw is the password of the LG machine, while $i represents the lg machine which is specified in the for loop.


<br>

### The Reboot Command


You can implement a “for loop” for the amount of screen number you have (i.e: 3) then execute:

```bash
'sshpass -p $pw ssh -t lg$i "echo $pw | sudo -S reboot"'
```

Where you can change $pw with the password of the LG machine, while $i represents the lg machine you specified in the for loop

Example of the function with the for loop:
```flutter
Future<void> reboot() async {
    final pw = _sshData.passwordOrKey;
    final user = _sshData.username;

    final result = await getScreenAmount();
    if (result != null) {
      screenAmount = int.parse(result);
    }

    for (var i = screenAmount; i >= 1; i--) {
      try {
        await _sshData
            .execute('sshpass -p $pw ssh -t lg$i "echo $pw | sudo -S reboot"');
      } catch (e) {
        // ignore: avoid_print
        print(e);
      }
    }
  }
```

<br>

### The shutDown command:

You can implement a “for loop” for the amount of screen number you have (i.e: 3) then execute:

```bash
'sshpass -p $pw ssh -t lg$i "echo $pw | sudo -S poweroff"'
```

Where you can change $pw with the password of the LG machine, while $i represents the lg machine you specified in the for loop

<br>

### Puts the given content into the `/tmp/query.txt` file

```bash
'echo "$content" > /tmp/query.txt'
```

Where you can change $content with the content you want to execute in /tmp/query.txt

<br>

### Sending KML to slave machine:

```bash
"echo '$content' > /var/www/html/kml/slave_$screen.kml"
```

Where you can change $content with the content you want to execute in on slave machine, and $screen with the slave screen number

<br>

### Clearing the kml function in flutter:

```dart
 /// Clears all `KMLs` from the Google Earth. The [keepLogos] keeps the logos
  /// after clearing (default to `true`).
  Future<void> clearKml({bool keepLogos = true}) async {
    String query =
        'echo "exittour=true" > /tmp/query.txt && > /var/www/html/kmls.txt';
    for (var i = 2; i <= screenAmount; i++) {
      String blankKml = KMLModel.generateBlank('slave_$i');
      query += " && echo '$blankKml' > /var/www/html/kml/slave_$i.kml";
    }


    if (keepLogos) {
      final kml = KMLModel(
        name: 'HAPIS-logos',
        content: '<name>Logos</name>',
        screenOverlay: ScreenOverlayModel.logos().tag,
      );


      query +=
          " && echo '${kml.body}' > /var/www/html/kml/slave_$logoScreen.kml";
    }
    try {
      await _sshData.execute(query);
    } catch (e) {
      // ignore: avoid_print
      print(e);
    }
  }
```

<br>

### Flutter Function for sending placemarks only:

```dart
 Future<void> sendKmlPins(String pinsKml, String placemarkName) async {
    final fileName = '$placemarkName.kml';
    try {
      final kmlFile = await _fileService.createFile(fileName, pinsKml);


      await _sshData.uploadKml(kmlFile, fileName);


      await _sshData
          .execute('echo "\n$_url/$fileName" >> /var/www/html/kmls.txt');
    } catch (e) {
      // ignore: avoid_print
      print(e);
    }
  }
```

<br>

### Flutter Function for sending Tour to LG:

```dart
///Visualizing the uploaded KML on LG command: echo "http://lg1:81/$projectname.kml" > /var/www/html/kmls.txt'
  ///Sending tour to the Google Earth using the KML file and the tourname ex: Orbit
  /// Sends and starts a `tour` into the Google Earth.
  Future<void> sendTour(String tourKml, String tourName) async {
    final fileName = '$tourName.kml';
    try {
      final kmlFile = await _fileService.createFile(fileName, tourKml);


      await _sshData.uploadKml(kmlFile, fileName);


      await _sshData
          .execute('echo "\n$_url/$fileName" >> /var/www/html/kmls.txt');
    } catch (e) {
      // ignore: avoid_print
      print(e);
    }
  }
```

<br>

### Fly to function:

```dart
///Fly to functionality:
  /// Command to fly to a certain location: 'echo "flytoview=${flyto.generateLinearString()}" > /tmp/query.txt'
  /// Uses the [query] method to fly to some place in Google Earth according to the given [lookAt].
  /// See [LookAtModel].
  Future<void> flyTo(LookAtModel lookAt) async {
    try {
      await query('flytoview=${lookAt.linearTag}');
    } catch (e) {
      // ignore: avoid_print
      print(e);
    }
  }
```

<br>

### start and Stop tour commands:

```dart
 /// Uses the [query] method to play some tour in Google Earth according to  the given [tourName].
  /// Command: 'echo "playtour=Orbit" > /tmp/query.txt'
  Future<void> startTour(String tourName) async {
    try {
      await query('playtour=$tourName');
    } catch (e) {
      // ignore: avoid_print
      print(e);
    }
  }


  /// Uses the [query] method to stop all tours in Google Earth.
  Future<void> stopTour() async {
    try {
      await query('exittour=true');
    } catch (e) {
      // ignore: avoid_print
      print(e);
    }
  }
```

<br>

# KML common tags:

<br>

Some of the KML tags where you will need to replace with your own data or variables

### KML main body

```kml
<?xml version="1.0" encoding="UTF-8"?>
<kml xmlns="http://www.opengis.net/kml/2.2" xmlns:gx="http://www.google.com/kml/ext/2.2" xmlns:kml="http://www.opengis.net/kml/2.2" xmlns:atom="http://www.w3.org/2005/Atom">
  <Document>
    <name>$name</name>
    <open>1</open>
    <Folder>
      $content
      $screenOverlay
    </Folder>
  </Document>
</kml>
```

<br>

### Empty KML

```kml
<?xml version="1.0" encoding="UTF-8"?>
<kml xmlns="http://www.opengis.net/kml/2.2" xmlns:gx="http://www.google.com/kml/ext/2.2" xmlns:kml="http://www.opengis.net/kml/2.2" xmlns:atom="http://www.w3.org/2005/Atom">
  <Document id="$id">
  </Document>
</kml>
```

<br>

### Look At “Tag”
```kml
  <LookAt>
        <longitude>$longitude</longitude>
        <latitude>$latitude</latitude>
        <altitude>$altitude</altitude>
        <range>$range</range>
        <tilt>$tilt</tilt>
        <heading>$heading</heading>
        <gx:altitudeMode>$altitudeMode</gx:altitudeMode>
  </LookAt>
```

<br>

### Look At “Linear Tag”

```kml
<LookAt><longitude>$longitude</longitude><latitude>$latitude</latitude><altitude>$altitude</altitude><range>$range</range><tilt>$tilt</tilt><heading>$heading</heading><gx:altitudeMode>$altitudeMode</gx:altitudeMode></LookAt>
```

<br>

### Point model

```kml
 <Point>
        <gx:drawOrder>$drawOrder</gx:drawOrder>
        <gx:altitudeMode>$altitudeMode</gx:altitudeMode>
        <coordinates>$lng,$lat,$altitude</coordinates>
 </Point>
```

<br>

### Screen Overlay “tag”
```kml
<ScreenOverlay>
        <name>$name</name>
        <Icon>
          <href>$icon</href>
        </Icon>
        <color>ffffffff</color>
        <overlayXY x="$overlayX" y="$overlayY" xunits="fraction" yunits="fraction"/>
        <screenXY x="$screenX" y="$screenY" xunits="fraction" yunits="fraction"/>
        <rotationXY x="0" y="0" xunits="fraction" yunits="fraction"/>
        <size x="$sizeX" y="$sizeY" xunits="pixels" yunits="pixels"/>
</ScreenOverlay>
```

<br>

### Placemark “tag” with all its properties:

```kml
 <Style id="high-$id">
      <IconStyle>
        <scale>${scale + 0.5}</scale>
        <Icon>
          <href>http://lg1:81/$icon</href>
        </Icon>
        <hotSpot x="0.5" y="0.5" xunits="fraction" yunits="fraction" />
      </IconStyle>
    </Style>
    <Style id="normal-$id">
      <IconStyle>
        <scale>$scale</scale>
        <Icon>
          <href>http://lg1:81/$icon</href>
        </Icon>
        <hotSpot x="0.5" y="0.5" xunits="fraction" yunits="fraction" />
      </IconStyle>
      <BalloonStyle>
        <bgColor>ffffffff</bgColor>
        <text><![CDATA[
          $balloonContent
        ]]></text>
      </BalloonStyle>
    </Style>
    <Style id="line-$id">
      <LineStyle>
        <color>ff4444ff</color>
        <colorMode>normal</colorMode>
        <width>5.0</width>
        <gx:outerColor>ff4444ff</gx:outerColor>
        <gx:outerWidth>0.0</gx:outerWidth>
        <gx:physicalWidth>0.0</gx:physicalWidth>
        <gx:labelVisibility>0</gx:labelVisibility>
      </LineStyle>
      <PolyStyle>
        <color>00000000</color>
      </PolyStyle>
    </Style>
    <StyleMap id="$id">
      <Pair>
        <key>normal</key>
        <styleUrl>normal-$id</styleUrl>
      </Pair>
      <Pair>
        <key>highlight</key>
        <styleUrl>high-$id</styleUrl>
      </Pair>
    </StyleMap>
    <Placemark id="p-$id">
      <name>$name</name>
      <description><![CDATA[$description]]></description>
      ${lookAt == null ? '' : lookAt!.tag}
      <styleUrl>$id</styleUrl>
      ${point.tag}
      <visibility>${visibility ? 1 : 0}</visibility>
      <gx:balloonVisibility>0</gx:balloonVisibility>
    </Placemark>
    ${viewOrbit ? orbitTag : ''}
    ${tour != null ? tour!.tag : ''}
```

<br>

###  Placemark “pins only tag”
```kml
<Placemark>
      <Style id="${id}_icon">
        <IconStyle>
        <scale>1.0</scale> <!-- increase the size of the icon by a factor of 10 -->
          <Icon>
            <href>$icon</href>
          </Icon>
        </IconStyle>
      </Style>
      <styleUrl>#${id}_icon</styleUrl>
      ${point.tag}
</Placemark>
```

<br>

### Placemark Orbit “tag”
```kml
 <Placemark>
      <name>Orbit - $name</name>
      <styleUrl>line-$id</styleUrl>
      ${line!.tag}
 </Placemark>
```

<br>

###  Placemark Balloon Only “tag”
```kml
<Style id="balloon-$id">
      <BalloonStyle>
        <bgColor>000000</bgColor>
        <text><![CDATA[
         <html>
          <body style="font-family: montserrat, sans-serif; font-size: 18px; width: 400px; display: flex; justify-content: center; align-items: center;">
            <div style="background-color: #ffffff; padding: 10px; border-radius: 5px; box-shadow: 0 2px 4px rgba(0, 0, 0, 0.3);">
              <span style="color: black;">$balloonContent</span> <!-- Content of the balloon with red color -->
            </div>
          </body>
        </html>
        ]]></text>
      </BalloonStyle>
      <LabelStyle>
        <scale>0</scale>
      </LabelStyle>
      <IconStyle>
        <scale>0</scale>
      </IconStyle>
    </Style>
    <Placemark>
      <name>$name-Balloon</name>
      <styleUrl>#balloon-$id</styleUrl>
      ${point.tag}
      <gx:balloonVisibility>${balloonContent.isEmpty ? 0 : 1}</gx:balloonVisibility>
    </Placemark>
```

<br>

### Orbit kml file

```kml
<?xml version="1.0" encoding="UTF-8"?>
      <kml xmlns="http://www.opengis.net/kml/2.2" xmlns:gx="http://www.google.com/kml/ext/2.2" xmlns:kml="http://www.opengis.net/kml/2.2" xmlns:atom="http://www.w3.org/2005/Atom">
        <gx:Tour>
          <name>Orbit</name>
          <gx:Playlist>
            $content
          </gx:Playlist>
        </gx:Tour>
      </kml>
```

<br>

### Function that returns orbit tag

```dart
/// Generates the `orbit` tag based on the given [lookAt].
  static String tag(LookAtModel lookAt) {
    String content = '';

    double heading = double.parse(lookAt.heading);
    int orbit = 0;


    while (orbit <= 36) {
      if (heading >= 360) {
        heading -= 360;
      }


      content += '''
            <gx:FlyTo>
              <gx:duration>1.2</gx:duration>
              <gx:flyToMode>smooth</gx:flyToMode>
              <LookAt>
                  <longitude>${lookAt.longitude}</longitude>
                  <latitude>${lookAt.latitude}</latitude>
                  <heading>$heading</heading>
                  <tilt>60</tilt>
                  <range>${lookAt.range}</range>
                  <gx:fovy>60</gx:fovy>
                  <altitude>${lookAt.altitude}</altitude>
                  <gx:altitudeMode>${lookAt.altitudeMode}</gx:altitudeMode>
              </LookAt>
            </gx:FlyTo>
          ''';


      heading += 10;
      orbit += 1;
    }


    return content;
  }

```

<br>

### Tour KML
```kml
<?xml version="1.0" encoding="UTF-8"?>
<kml xmlns="http://www.opengis.net/kml/2.2" xmlns:gx="http://www.google.com/kml/ext/2.2" xmlns:kml="http://www.opengis.net/kml/2.2" xmlns:atom="http://www.w3.org/2005/Atom">
  <Document>
    <name>Tour</name>
    <open>1</open>
    <Folder>
      $tag
    </Folder>
  </Document>
</kml>
```

<br>


### Tour Tag
```kml
 <gx:Tour>
      <name>$name</name>
      <gx:Playlist>
        $_updates
      </gx:Playlist>
 </gx:Tour>
```

<br>

These are the main commands and functions you might use in any LG project















