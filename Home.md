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
  

<a name="Installation"></a>
<br />
## Installation
> $ npm install freebird --save


<a name="Usage"></a>
<br />
## Usage


```js
var Freebird = require('freebird'),
    bleCore = require('freebird-netcore-ble'),
    mqttCore = require('freebird-netcore-mqtt'),
    coapCore = require('freebird-netcore-coap'),
    zigbeeCore = require('freebird-netcore-zigbee');

var freebird = new Freebird([ bleCore, mqttCore, coapCore, zigbeeCore ]);

freebird.start(function (err) {
    console.log('Server started');
});

freebird.on('ready', function () {
    
});

freebird.on('devIncoming', function (dev) {
    
});

freebird.on('gadIncoming', function (gad) {
    
});
