# AdHocLib Wiki

Welcome to the AdHocLib wiki!

AdHocLib is a library which allows to create and manage ad hoc connections on Android mobile devices. It is designed for my master thesis at the Université de Liège (Montefiore Institute). It works both with Bluetooth and Wi-Fi Direct technologies. It is compatible with Android Minimum SDK 16 (Android 4.1 - JELLY_BEAN). 

In this wiki, the installation, and documentation of the library are discussed.

## 1. Installation

The easiest way to get started is to install the library via Maven and jCenter. In order to do this, add the following line in your project _build.gradle_ (Project: your_app_name):

```
maven {
    url  "https://dl.bintray.com/gaulthiergain/com.montefiore.gaulthiergain.adhoclib"
}
```

In your _build.gradle_ (Module: app), add the following lines in the dependencies block code:

```
dependencies {
    implementation 'com.montefiore.gaulthiergain.adhoclib:adhoclibrary:1.0.1'
    //...
}
```

If you want to develop Android applications by including the code source, you must first download the library on the main git page. After downloading the zip code, the library can be added automatically via Gradle by adding the following instructions.

In your _build.gradle_ (Module: app), add the following line in the dependencies block code:

```
dependencies {
    implementation project(":adhoclibrary")
    //...
}
```

In your _settings.graddle_ (Project Settings) file, add the following lines at the end of your file:

```
include ':adhoclibrary'
project (':adhoclibrary').projectDir = new File('/Users/your_repository/AdHocLib/adhoclibrary')
```

Add also the Jackson (json) dependencies in your _build.gradle_ (Module: app) file:

```
dependencies {
    //...
    implementation 'com.fasterxml.jackson.core:jackson-databind:2.8.8'
    implementation 'com.fasterxml.jackson.core:jackson-core:2.8.8'
    implementation 'com.fasterxml.jackson.core:jackson-annotations:2.8.8'
    //...
}
``` 

## 2. Documentation

After a successful installation, your are able to use the functions provided by the library. Its API is very simple. It uses callback to manage notification and is based on a concurrency architecture. It supports Bluetooth and Wi-Fi Direct technologies. In the case of Wi-Fi Direct, it does not support multi-hop communications (and mesh network) however, the library allows to circumvent this problem by providing a hybrid approach via Bluetooth. In other words, several groups of Wi-Fi Direct devices can be interconnected by Bluetooth connections. Multi-hop connections are managed by the AODV routing protocol. 

Regarding APIs, all the communications are handled by the _TransferManager_ class. This class is a wrapper that manages and encapsulates Wi-Fi Direct and Bluetooth technologies. In order to establish ad hoc communication, you need to instantiate a _TransferManager_ object:

```java
TransferManager = new TransferManager(boolean verbose, ListenerApp listenerApp)
```

This constructor takes two arguments. The first argument allows to enable debug/verbose mode in the logcat console. In verbose mode, the classname is always displayed to see the roadmap of process. The second argument is the callback listener to handle specific events. These ones are the following:

```java
ListenerApp listenerApp = new ListenerApp() {

    @Override
    public void onReceivedData(AdHocDevice adHocDevice, Object pdu) {
        // Message is received in single/multi-hop communications, the AdHocDevice object is the node which has sent the message (the source) and the PDU object represents the user message. 
    }

    @Override
    public void onForwardData(AdHocDevice adHocDevice, Object pdu) {
        // Message is forwarded in multi-hop communication, the AdHocDevice object is the node which forwards the message PDU object. This one contains the user message. 
    }

    @Override
    public void onConnectionClosed(AdHocDevice adHocDevice) {
        // Connection is successfully closed, the AdHocDevice object is the remote pair
    }

    @Override
    public void onConnectionClosedFailed(Exception e) {
        // An exception occurs when the connection is closed. The Exception object gives information about the error.
    }

    @Override
    public void processMsgException(Exception e) {
        // An exception occurs has occurred during processing incoming message. The Exception object gives information about the error.
    }

    @Override
    public void onConnection(AdHocDevice adHocDevice) {
        // Connection is successfully established, the AdHocDevice object is the remote pair.
    }

    @Override
    public void onConnectionFailed(Exception e) {
        // Connection fails, the Exception object gives information about the error.
    }
});
```

The _AdHocDevice_ class represents the main object to manage remote peer device. This classes contains several fields such as remote device's MAC address, remote device's name, device's type (Bluetooth or Wi-Fi) and a label. This one is a unique address which identifies a given mobile. By default, it is represented by a 128-bit UUID but it can be manually defined. The procedure to do it, will be explained further in the document.  

Concerning the _PDU_ field this one represents a generic object which is exchanged across the network. If you pass a custom object/class, this class needs to implement the Serializable Interface. 

After having instantiated a _TransferManager_ object, you can either launch the library with default configuration or update the library by providing custom configuration. To launch the default configuration, use the following code:

```java
transferManager.start(Context context);
```

In this case, you need to pass a _Context_ which represents the current context. It can be obtained by the `getApplicationContext()` method. In contrast, if you want to add some configurations to the library, you must update or provide a _Config_ object. 

This object contains several methods to update the library behavior. For instance, you can define the number of threads (for incoming connections), the listening port, the number of attempts, the transport protocol (for Wi-Fi Direct) and so on. By passing a Config object to this layer, changes will be automatically reflected at the lower layers. In order to avoid incorrect configurations, exceptions have been defined. The following snippet gives an example of custom configuration:

```java
// Config the library (optional)
transferManager.getConfig().setServerPort(52002)
transferManager.getConfig().setNbThreadBt(3)
transferManager.getConfig().setJson(false);
// Start the process
transferManager.start(getApplicationContext());
```

After initializing the library behavior, you can choose which technology to communicate. By default, services of the library are automatically started according to the enabled technology. In other words, if Bluetooth is enabled, the library will automatically handle all process related to Bluetooth communication. If you want to enable manually the service, you can use respectively the ```enableWifi(...)``` and ```enableBluetooth(...)``` methods.

Before communicate with remote device, you must discover them. In order to do this, you must use the discovery method of the _TransferManager_ class:

```java
void discovery(DiscoveryListener discoveryListener)
```

This method takes an argument which is a callback listener to handle specific discovery-related events:

```java
transferManager.discovery(new DiscoveryListener() {
    @Override
    public void onDeviceDiscovered(AdHocDevice adHocDevice) {
        // Device discovered, the AdHocDevice object represents the remote device.
    }

    @Override
    public void onDiscoveryStarted() {
        // Discovery is started
    }

    @Override
    public void onDiscoveryFailed(Exception exception) {
        // Discovery fails, the Exception object gives information about the error.
    }

    @Override
    public void onDiscoveryCompleted(HashMap<String, AdHocDevice> mapAddressDevice) {
        // The complete discovery procedure is finished, the mapAddressDevice contains a hash map of AdHocDevice objects which represent the remote device.
    }
});
```

When the discovery is finished, you are now able to connect and exchange data with others devices. In order to do this, you must first establish a connection by using the following method:

```java
void connect(AdHocDevice adHocDevice);
```

This method takes as argument an _AdHocDevice_ object which represents a remote device. When this method is called, the result will be handled by the _ListenerApp_ depending the status of the connection (succeeded or failed). In the case of the devices are not paired, a dialog box appears to establish the pairing between them. If it is already the case, this dialog box does not appear. 

Once, the connection is established, you can send data to the remote node by using the send method:

```java
void sendMessageTo(Object message, AdHocDevice adHocDevice);
```

This method takes a generic input object to send across the network. The _AdHocDevice_ parameter represents the device (destination) which must receive the packet. There exist also others methods to send data such as ```broadcast``` which respectively sends the message to all the directly connected nodes.

Concerning multi-hop communications, the library allows to manage it via a hybrid approach. Indeed, due to API limitations, Wi-Fi Direct does not support multipoint communications, however the library allows to connect several Wi-Fi groups by Bluetooth connections. To send a message to a node which is not directly connected, you must not change anything. The library automatically handles this scheme thanks to the AODV protocol. However you need to provide the remote destination node. There exist two approaches to do it: either you define yourself the label address of the nodes (via the _Config_ class) or either you use the flooding service which allows to know all the nodes which are present in the network. In this case you must set the flag of the ```setConnectionFlooding()``` method to true.

And Voila! You have successfully achieved this tutorial. You can now create majestic apps to manage ad hoc network in a very simple way ! This tutorial provides only a high overview of the library. If you want further information, consider the next section. 

# 3. Sample Apps & Javadoc

Several (proof of concept) of applications can help to build a first program. Theses are available here:
* [A Walkie-Talkie application](https://github.com/gaulthiergain/WalkieTalkie)
* [A Slide sharing application](https://github.com/gaulthiergain/SlidesAdHoc)
* [A Multiplayer Simon Game](https://github.com/gaulthiergain/SimonGameAdHoc)
* [A Text-messaging application](https://github.com/gaulthiergain/ChatAdHoc)
* [A Distributed cache application](https://github.com/gaulthiergain/DistributedCache)

JavaDoc is available here: https://github.com/gaulthiergain/adhoclibjavadoc

# 4. Structure

├── java<br>
│&nbsp;└── com<br>
│&nbsp;&nbsp;└── montefiore<br>
│&nbsp;&nbsp;&nbsp;└── gaulthiergain<br>
│&nbsp;&nbsp;&nbsp;└── adhoclibrary<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;├── appframework<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;├── AutoTransferManager.java<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;├── Config.java<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;├── ListenerAction.java<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;├── ListenerAdapter.java<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;├── ListenerApp.java<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;├── TransferManager.java<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;└── exceptions<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;&nbsp;├── BadServerPortException.java<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;&nbsp;└── MaxThreadReachedException.java<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;├── datalink<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;├── bluetooth<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;│&nbsp;&nbsp;├── BluetoothAdHocDevice.java<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;│&nbsp;&nbsp;├── BluetoothAdHocManager.java<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;│&nbsp;&nbsp;├── BluetoothClient.java<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;│&nbsp;&nbsp;├── BluetoothServer.java<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;│&nbsp;&nbsp;└── BluetoothUtil.java<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;├── exceptions<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;│&nbsp;&nbsp;├── BluetoothBadDuration.java<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;│&nbsp;&nbsp;├── DeviceException.java<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;│&nbsp;&nbsp;├── GroupOwnerBadValue.java<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;│&nbsp;&nbsp;└── NoConnectionException.java<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;├── json<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;│&nbsp;&nbsp;├── DataDeserializer.java<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;│&nbsp;&nbsp;├── MessageDeserializer.java<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;│&nbsp;&nbsp;└── Serializer.java<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;├── service<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;│&nbsp;&nbsp;├── AdHocDevice.java<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;│&nbsp;&nbsp;├── DiscoveryListener.java<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;│&nbsp;&nbsp;├── ListenServiceThread.java<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;│&nbsp;&nbsp;├── Service.java<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;│&nbsp;&nbsp;├── ServiceClient.java<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;│&nbsp;&nbsp;├── ServiceConfig.java<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;│&nbsp;&nbsp;├── ServiceMessageListener.java<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;│&nbsp;&nbsp;└── ServiceServer.java<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;├── sockets<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;│&nbsp;&nbsp;├── AdHocServerSocketBluetooth.java<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;│&nbsp;&nbsp;├── AdHocServerSocketWifi.java<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;│&nbsp;&nbsp;├── AdHocSocketBluetooth.java<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;│&nbsp;&nbsp;├── AdHocSocketWifi.java<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;│&nbsp;&nbsp;├── IServerSocket.java<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;│&nbsp;&nbsp;├── ISocket.java<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;│&nbsp;&nbsp;└── SocketManager.java<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;├── threadmanager<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;│&nbsp;&nbsp;├── ListSocketDevice.java<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;│&nbsp;&nbsp;├── ThreadClient.java<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;│&nbsp;&nbsp;└── ThreadServer.java<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;├── udpwifi<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;│&nbsp;&nbsp;├── UdpClient.java<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;│&nbsp;&nbsp;├── UdpPDU.java<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;│&nbsp;&nbsp;├── UdpPeers.java<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;│&nbsp;&nbsp;└── UdpServer.java<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;├── util<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;│&nbsp;&nbsp;├── Header.java<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;│&nbsp;&nbsp;├── MessageAdHoc.java<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;│&nbsp;&nbsp;└── Utils.java<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;└── wifi<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;&nbsp;├── ConnectionWifiListener.java<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;&nbsp;├── WiFiDirectBroadcastConnection.java<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;&nbsp;├── WiFiDirectBroadcastDiscovery.java<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;&nbsp;├── WifiAdHocDevice.java<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;&nbsp;├── WifiAdHocManager.java<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;&nbsp;├── WifiClient.java<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;&nbsp;└── WifiServer.java<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└── network<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;├── aodv<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;├── AodvHelper.java<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;├── AodvManager.java<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;├── AodvMessage.java<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;├── Constants.java<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;├── Data.java<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;├── EntryRoutingTable.java<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;├── RERR.java<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;├── RREP.java<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;├── RREQ.java<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;├── RoutingTable.java<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;└── TypeAodv.java<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;├── datalinkmanager<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;├── AbstractWrapper.java<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;├── DataLinkManager.java<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;├── FloodMsg.java<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;├── IWrapperWifi.java<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;├── ListenerDataLink.java<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;├── Neighbors.java<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;├── WrapperBluetooth.java<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;├── WrapperConnOriented.java<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;├── WrapperWifi.java<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;└── WrapperWifiUdp.java<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└── exceptions<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;├── AodvAbstractException.java<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;├── AodvMessageException.java<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;├── AodvUnknownDestException.java<br>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└── AodvUnknownTypeException.java<br>