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

In your your _build.gradle_ (Module: app), add the following lines in the dependencies block code:

```
dependencies {
    implementation 'com.montefiore.gaulthiergain.adhoclib:adhoclibrary:1.0.1'
    //...
}
```

If you want to develop Android applications by including the code source, you must first download the library on the main git page. After downloading the zip code, the library can be added automatically via Gradle by adding the following instructions.

In your your _build.gradle_ (Module: app), add the following line in the dependencies block code:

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

## 3. Structure



## 2. Documentation

After a successful installation, your are able to use the functions provided by the library. Its API is very simple. It uses callback to manage notification and is based on a concurrency architecture. It supports Bluetooth and Wi-Fi Direct technologies. In the case of Wi-Fi Direct, it does not support multi-hop communications (and mesh network) however, the library allows to circumvent this problem by providing a hybrid approach via Bluetooth. In other words, several group of Wi-Fi Direct devices can be interconnected by Bluetooth connection. Multi-hops connection are managed by the AODV routing protocol. 

Regarding APIs, all the communications are managed by the _TransferManager_ class. This class is a wrapper that manages and encapsulates Wi-Fi Direct and Bluetooth technologies. In order to establish ad communication, you need to instantiate a _TransferManager_ object:

```java
TransferManager = new TransferManager(boolean verbose, ListenerApp listenerApp)
```

Its constructor takes two arguments. The first argument allows to enable debug/verbose mode in the logcat console. In verbose mode, the classname is always displayed to see the roadmap of process. The second argument is the callback listener to handle specific events. These ones are the following:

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

The _AdHocDevice_ class represents the main object to manage remote peer device. This classes contains several fields such as remote device's MAC address, remote device's name, device's type (Bluetooth or Wi-Fi) and a label. This one is a unique address which identifies a given mobile. By default, it is represented by a 128-bit UUID but it can be manually defined. The process to do it, will be explain further in the document.  

Concerning the _PDU_ field this one represents a generic object which is exchanged across the network. If you pass a custom object/class, this class needs to implement the Serializable Interface. 

After having instantiated a _TransferManager_ object, you can either launch the library with default configuration or update the library by providing custom configuration. To launch the default configuration, use the following code:

```transferManager.start(Context context);```

In this case, you need to pass a _Context_ which represents the current context. It can be obtained by the `getApplicationContext()` method. In contrast, if you want bring some configurations to the library, you must update or provide a _Config_ object. 