# Coding Issues & their Solutions

<br>

Working with Liquid Galaxy in the code could be challenging, and I have faced multiple challenges and issues while working with the Liquid Galaxy System part in my application, and by the help of the liquid galaxy community, I was able to solve the issues.

I wanted to share all the issues I faced, in case it might help future developers later on.


### Liquid Galaxy System Connection

First of all , a common challenge that always face developers when first trying to connect the tablet app to the liquid galaxy system is having the app connect in Debug mode, while in Release mode its not connected. 

The reason for this, is that sometimes the package used for the SSH is not updated or doesn't work for release mode. And each language has its own package, for my project since I was working with flutter, at first I used SSH2 package, but it was not updated and didn’t work in Release mode, which made me switch to dartssh2 package where you can find [here](https://pub.dev/packages/dartssh2)

This is the function for setting the client:

```dart
The function returns a future String where if the result is “” then setting client was successful and otherwise, it returns the error message that will be printed to the user later.

/// Sets a client with the given [ssh] info.
  Future<String?> setClient(SSHModel ssh) async {
    String result = "";


    try {
      final socket = await SSHSocket.connect(ssh.host, ssh.port,
          timeout: const Duration(seconds: 36000000));
      String? password;
      bool isAuthenticated = false;


      _client = SSHClient(
        socket,
        onPasswordRequest: () {
          password = ssh.passwordOrKey;


          return password;
        },
        username: ssh.username,
        onAuthenticated: () {
          isAuthenticated = true;
        },
        keepAliveInterval: const Duration(seconds: 36000000),
      );


      /// Add a delay before checking isAuthenticated
      await Future.delayed(const Duration(seconds: 10));


      if (isAuthenticated) {
      } else {
        // If the client is not authenticated, indicate a failed connection
        throw Exception('SSH authentication failed');
      }


      // Perform other operations on the connected socket
    } catch (e) {
      result = "Failed to connect to the SSH server: $e";
    }


    return result;
  }
```
<br>


This is the function for connecting to the liquid galaxy system:

The function returns the string from the setClient function, and I used the provider in flutter  to retrieve the connection info gotten from user input in the configuration screen.

```dart
Future<String?> init(BuildContext context) async {
    final settings = Provider.of<Connectionprovider>(context, listen: false);
    String? result = await setClient(SSHModel(
      username: settings.connectionFormData.username,
      host: settings.connectionFormData.ip,
      passwordOrKey: settings.connectionFormData.password,
      port: settings.connectionFormData.port,
    ));
    _username = settings.connectionFormData.username;
    _host = settings.connectionFormData.ip;
    _passwordOrKey = settings.connectionFormData.password;
    _port = settings.connectionFormData.port;
    _numberOfScreens = settings.connectionFormData.screenAmount;


    notifyListeners();
    return result;
  }
```

<br>
<br>

### Lost Connection to the Liquid Galaxy System

While I was testing the LG functionalities and HAPIS buttons, I noticed that after a short time, the connection was lost somehow, and I had to manually go connect again to the LG from the configuration page. From the user's view, he wouldn't know what the problem was, and he wouldn’t manually connect again, so I had to think of something to avoid this.

I made a reconnect function as follows:

```dart
 /// reconnects with the client again every 30 seconds while the app is running with given `ssh` info
  reconnectClient(SSHModel ssh) async {
    try {
      final socket = await SSHSocket.connect(ssh.host, ssh.port,
          timeout: const Duration(seconds: 36000000));
      String? password;


      _client = SSHClient(
        socket,
        onPasswordRequest: () {
          password = ssh.passwordOrKey;
          return password;
        },
        username: ssh.username,
        keepAliveInterval: const Duration(seconds: 36000000),
      );


      // Perform other operations on the connected socket
    } catch (e) {
      print('Failed to connect to the SSH server: $e');
    }
  }
```

The functions is similar to setClient, but without checking on the authentication which takes time, so as not to lag the application.


Then I called this function from the main after (runApp method) as follows:

```dart
Timer.periodic(const Duration(seconds: 30), (timer) async {
    final sshData =
        Provider.of<SSHprovider>(navigatorKey.currentContext!, listen: false);


    final settings = Provider.of<Connectionprovider>(
        navigatorKey.currentContext!,
        listen: false);
    sshData.reconnectClient(SSHModel(
      username: settings.connectionFormData.username,
      host: settings.connectionFormData.ip,
      passwordOrKey: settings.connectionFormData.password,
      port: settings.connectionFormData.port,
    ));
  });
```

And after the main method you add:

```dart
final GlobalKey<NavigatorState> navigatorKey = GlobalKey<NavigatorState>();
```

<br>
<br>


### Not seeing changes on LG instantly

I had a problem while I was working with kml files, the changes weren’t showing instantly on the LG, and I had to relaunch to see the balloons for example, or see if all KMLs were cleared.

To fix this go to the slave machine, select View => Side bar and the .kml file for the slave appears on “Solo KML”. Right click on it and go to properties, check the Refresh tab: Time-Based Refresh, and select “When: periodically” and select the time you want to refresh the slave KMLs.

Here are some screenshots:

<div style="display: flex; justify-content: center;">
  <img src="https://github.com/Mahy02/HAPIS-Refurbishment--Humanitarian-Aid-Panoramic-Interactive-System-/blob/week8/hapis/assets/images/wikiss/Screenshot%202023-08-21%20023957.png" alt="Liquid Galaxy logo" width="200" style="margin-right: 20px;">
  <img src="https://github.com/Mahy02/HAPIS-Refurbishment--Humanitarian-Aid-Panoramic-Interactive-System-/blob/week8/hapis/assets/images/wikiss/Screenshot%202023-08-21%20024009.png" alt="GsoC logo" width="700">
</div>


<br>
<br>


### Having trouble with values “Longitude, Latitude, Altitude …..”

To find POI values, you best use this way:

1. open Google Earth Website: [Google Earth](https://earth.google.com/web/@0,0,0a,22251752.77375655d,35y,0h,0t,0r)

2. Search for your POI:

<img src="https://github.com/Mahy02/HAPIS-Refurbishment--Humanitarian-Aid-Panoramic-Interactive-System-/blob/week8/hapis/assets/images/wikiss/Screenshot%202023-08-21%20024019.png" alt="ss" width="400" style="margin-right: 20px;">



3. Projects => create => create kml file



<img src="https://github.com/Mahy02/HAPIS-Refurbishment--Humanitarian-Aid-Panoramic-Interactive-System-/blob/week8/hapis/assets/images/wikiss/Screenshot%202023-08-21%20024026.png" alt="ss" width="400" style="margin-right: 20px;">


4. Add placemark

<img src="https://github.com/Mahy02/HAPIS-Refurbishment--Humanitarian-Aid-Panoramic-Interactive-System-/blob/week8/hapis/assets/images/wikiss/Screenshot%202023-08-21%20024038.png" alt="ss" width="400" style="margin-right: 20px;">


5. Put the placemark on the POI

6. Then you can find the values you need here:
<img src="https://github.com/Mahy02/HAPIS-Refurbishment--Humanitarian-Aid-Panoramic-Interactive-System-/blob/week8/hapis/assets/images/wikiss/Screenshot%202023-08-21%20024044.png" alt="ss" width="400" style="margin-right: 20px;">


<br>
<br>

Also, if you are working with flutter, you can extract latitude and longitude from a given address location using geocoding package in flutter, where you can find its installation documentation from [here](https://pub.dev/packages/geocoding/install)

Then you can implement a function like this:

```dart
Future<LatLng> getCoordinates(String address) async {
  List<Location> locations = await locationFromAddress(address);
  Location location = locations.first;
  return LatLng(location.latitude, location.longitude);
}

class LatLng {
  final double latitude;
  final double longitude;


  LatLng(this.latitude, this.longitude);
}
```

Then you can use it later like this:

```dart
final LatLng cityCoordinates = await getCoordinates(widget.city);
```

However, this only gives you the latitude and longitude, so to determine the rest, you can try understanding more about each value and you need to understand when to use “ Look At” and when to use “Camera”

You can find more from [here](https://developers.google.com/kml/documentation/cameras)

<br>
<br>