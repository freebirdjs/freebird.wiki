<br />

<img src="https://lh6.googleusercontent.com/GyhaSDdTMgS_jZiuF3q6MHazgAopUhqfF1eipf8KN5YFmOiFkJelAloSmgK4n215sS5x9vmmgOv4_w=w1679-h871" align="right" height="96" width="96" />
  
<a name="WhatIsFreebird"></a>
## What is freebird?

freebird is a Node.js IoT framework for creating a heterogeneous machine network. 

  
<a name="Features"></a>
<br />
## Features

* Manages multi/cross protocols with a single unified interface.
* Supports BLE, ZigBee, CoAP, and MQTT machine networks. (LoRa is coming soon.)
* Supports proprietary protocols.
* Uses _Netcore_, _Device_, and _Gadget_ classes to model the real-world machine networks.
* Application data model based on the concept of Smart Object ([IPSO](https://www.ipso-alliance.org/ipso-community/resources/smart-objects-interoperability/)).
* Based-on Node.js. This brings possibilities for IoT/WoT applications.  
  
<img src="https://lh3.googleusercontent.com/H7UUSZsFv72wdOEsJkOemtdcA_j3CQPbe1DPeKVvLE67vAwluRE9OXiCX7Cd8pGjr0Nq7zseejbQfQ=w1919-h900-rw" align="center" width=85% />


<a name="Installation"></a>
<br />
## Installation
> $ npm install freebird --save


<a name="Usage"></a>
<br />
## Usage

To use the freebird, just new an instance of Freebird class with various netcores for different protocols.  
  
If you like a RPC channel for your apps to communicate with freebird, you can use the [freebird-rpc](https://github.com/freebirdjs/freebird-rpc) to establish a real-time and bidirectional channel to meet your needs.


```js
var Freebird = require('freebird'),
    bleCore = require('freebird-netcore-ble')('noble'),
    mqttCore = require('freebird-netcore-mqtt')(),
    coapCore = require('freebird-netcore-coap')(),
    zigbeeCore = require('freebird-netcore-zigbee')('dev/ttyACM0');

var fbRpc = require('freebird-rpc'),
    http = require('http'),
    rpcServer = fbRpc.createServer(
        http.createServer().listen(3000)
    );

// Create a freebird server that manages BLE, MQTT, CoAP, and ZigBee machines
var freebird = new Freebird([ bleCore, mqttCore, coapCore, zigbeeCore ]);

// websocket RPC channel for real-time IoT apps
freebird.addTransport(rpcServer);

// start the server
freebird.start(function (err) {
    console.log('Server started');

    // Allow remote machines to join the network within 180 secs
    freebird.permitJoin(180);
});

freebird.on('ready', function () {
    // ...
});

freebird.on('devIncoming', function (dev) {
    // ...
});

freebird.on('gadIncoming', function (gad) {
    // ...
});
```

<br />
  
<br />
  