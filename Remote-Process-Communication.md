<br />

The freebird is a framework to manage a machine network composed of various protocols, such as BLE, ZigBee, MQTT, and CoAP, with a single unified interface. This makes things easier for developers to build an IoT web apps or mobile apps.
  
<br />

### We need a channel for remote communications

To communicate with freebird, a client/server model will be applied

Think of that the freebird is a server, and the next question is how do to communicate with it

In the process of establishing webapp, due to the communcation between the web client and the web server is remotely, so you need to build a RPC channel to do Remote Process Communication. 

There are many ways to implement RPC channel, you can use TCP socket, RESTful APIs, WebSocket, etc. And Developers should define RPC interface according to their application type.

<br />

### How to add a transport for RPC

There is a module freebird-transport for developers to create their own transportation for RPC, please see the document of how to create the transportation to communicate with freebird framework. After the transportation is created, you can call freebird.addTransport() to add the transportation to freebird for RPC messaging.

Here is a example of how to create a transportation and add to freebird:

...

We have already implemented a transportation freebird-rpc using WebSocket protocol. It provide methods to create RPC client and RPC server for real-time remote communication. The following is a simple example of how to using freebird-rpc in freebird:

...

<br />

### Make your own RPC channel
  
<br />
  
<br />
  