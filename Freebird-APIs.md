
This is the API document for freebird 

## Netcore APIs
  

| API                                     | Description                                                                               |
|-----------------------------------------|-------------------------------------------------------------------------------------------|
| **Constructor**                         | -                                                                                         |
| [new Freebird()](#API_getName)          | Get netcore name.                                                                         |
| **Basic Medthods**                      | -                                                                                         |
| [findById()](#API_isEnabled)            | To see if the netcore is enabled.                                                         |
| [findByNet()](#API_isRegistered)        | To see if the netcore has been registered to freebird.                                    |
| [filter()](#API_isJoinable)             | To see if the netcore is currently allowing devices to join the network.                  |
| [addTransport()](#API_enable)           | Enable netcore. Transportation is active when netcore is enabled.                         |
| **Network Management**                  | -                                                                                         |
| [start()](#API_start)                   | Start the netcore.                                                                        |
| [stop()](#API_stop)                     | Stop the netcore.                                                                         |
| [reset()](#API_reset)                   | Reset the network controller.                                                             |
| [permitJoin()](#API_permitJoin)         | Let the netcore allow devices to join its network.                                        |
| [remove()](#API_remove)                 | Remove a remote device from the network.                                                  |
| [ban()](#API_ban)                       | Ban a device from the network.                                                            |
| [unban()](#API_unban)                   | Unban a device.                                                                           |
| [ping()](#API_ping)                     | Ping a remote device.                                                                     |
| [maintain()](#API_maintain)             | Maintain all remote devices of the netcore.                                               |
| **Remote Device Operation**             | -                                                                                         |
| [Device Class](#API_resetTraffic)       | Reset the traffic record.                                                                 |
| **Remote Gadget Operation**             | -                                                                                         |
| [Gadget Class()](#API_getBlacklist)     | Get the blacklist of banned devices. This method returns an array of permanent addresses. |
  
</br>



* Constructor
  - [new Freebird()]()
* Basic Medthods
  - [findById()]()
  - [findByNet()]()
  - [filter()]()
  - [addTransport()]()
* Network Management
  - [start()]()
  - [stop()]()
  - [reset()]()
  - [permitJoin()]()
  - [remove()]()
  - [ban()]()
  - [unban()]()
  - [ping()]()
  - [maintain()]()
* Remote Device Operation
  - [Device Class](https://github.com/freebirdjs/freebird-base/wiki/Device-Class)
* Remote Gadget Operation
  - [Gadget Class](https://github.com/freebirdjs/freebird-base/wiki/Gadget-Class)


<a name="API_Freebird"></a>
<br />
********************************************
### new Freebird(netcores[, options])
Create a server instance of the `Freebird` class. This document will use `freebird` to denote the server.

**Arguments:**  

1. `netcores` (_Array_): An array of netcores to register to the freebird server, where each element in the array must be an instance of the `Netcore` class. Currently, there are netcores of **BLE**, **ZigBee**, **CoAP, **MQTT** provided by this project. In addition, you can create your own netcore to work with freebird.  
2. `options` (_Object_): `options` is an optional configuration. This is reserved for future use.  

**Returns:**  

* (_Object_): freebird  

**Examples:**  
  
```js
var Freebird = require('freebird'),
    bleCore = require('freebird-netcore-ble')(),
    mqttCore = require('freebird-netcore-mqtt')(),
    coapCore = require('freebird-netcore-coap')(),
    zigbeeCore = require('freebird-netcore-zigbee')();

var freebird = new Freebird([ bleCore, mqttCore, coapCore, zigbeeCore ]);
```

<a name="API_findById"></a>
<br />
********************************************
### .findById(type, id)
Find a netcore by name, or find a device/gadget by id. If you like to find a device/gadget by **address**, please use `.findByNet()`.  
  
**Arguments:**  

1. `type` (_String_): Only accepts `'netcore'`, `'device'`, or `'gadget'` to find a netcore, a device, or  a gadget, respectively.  
2. `id` (_String_ | _Number_): `id` is the netcore name when finding for a netcore. `id` is a number when finding for a device or a gadget.  

**Returns:**  

* (_Object_): Found component, otherwise `undefined`  

**Examples:**  
  
```js
// find netcore by name
freebird.findById('netcore', 'foo_netcore');        // netcore instance
freebird.findById('netcore', 'no_such_netcore');    // undefined (netcore not found)

// find device by id
freebird.findById('device', 88);    // device instance
freebird.findById('device', 999);   // undefined (device not found)

// find gadget by id
freebird.findById('gadget', 120);   // gadget instance
freebird.findById('gadget', 777);   // undefined (gadget not found)
```

<a name="API_findByNet"></a>
<br />
********************************************
### .findByNet(type, ncName[, permAddr[, auxId]])
Find a netcore, a device, or a gadget by network parameters.  

* To find a netcore: `findByNet('netcore', ncName)`
* To find a device: `findByNet('device', ncName, permAddr)`
* To find a gadget: `findByNet('gadget', ncName, permAddr, auxId)`
  
**Arguments:**  

1. `type` (_String_): Only accepts `'netcore'`, `'device'`, or `'gadget'` to find a netcore, a device, or  a gadget, respectively.  
2. `ncName` (_String_): Netcore name.  
3. `permAddr` (_String_): Device permanent address which is required when finding for a device or a gadget.  
4. `auxId` (_String_ | _Number_): Gadget auxiliary id which is required when finding for a gadget.  

**Returns:**  

* (_Object_): Found component, otherwise `undefined`  

**Examples:**  
  
```js
// find netcore by name
freebird.findByNet('netcore', 'foo_netcore');       // netcore instance
freebird.findByNet('netcore', 'no_such_netcore');   // undefined (netcore not found)

// find device by its network info
freebird.findByNet('device', 'foo_netcore', '00:0c:29:3e:1b:d2');       // device instance
freebird.findByNet('device', 'no_such_netcore', '00:0c:29:3e:1b:d2');   // undefined (not found)
freebird.findByNet('device', 'foo_netcore', '00:00:00:00:00:00');       // undefined (not found)

// find gadget by its network info
freebird.findByNet('gadget', 'foo_netcore', '00:0c:29:3e:1b:d2', 'humidity/2');     // gadget instance
freebird.findByNet('gadget', 'no_such_netcore', '00:0c:29:3e:1b:d2', 'humidity/2'); // undefined (not found)
freebird.findByNet('gadget', 'foo_netcore', '00:00:00:00:00:00', 'humidity/2');     // undefined (not found)
freebird.findByNet('gadget', 'foo_netcore', '00:0c:29:3e:1b:d2', 'no_such_auxId');  // undefined (not found)
```

<a name="API_filter"></a>
<br />
********************************************
### .filter(type, pred)
This method returns an array of netcores, devices, or gadgets which contains all elements of `pred` returns truthy for.  
  
**Arguments:**  

1. `type` (_String_): Only accepts `'netcore'`, `'device'`, or 'gadget'` to find netcores, devices, or gadgets that meet the prediction, respectively.  
2. `pred` (_Function_): `function (obj) {}`, the function invoked per iteration in a netcores, devices, or gadget collection.  

**Returns:**  

* (_Array_): Returns the new filtered array of components  

**Examples:**  

```js
// filter for enabled netcores
freebird.filter('netcore', function (nc) {
    return nc.isEnabled();
});

// filter for enabled devices
freebird.filter('device', function (dev) {
    return dev.isEnabled();
});

// filter for enabled gadgets
freebird.filter('gadget', function (gad) {
    return gad.isEnabled();
});
```

<a name="API_addTransport"></a>
<br />
********************************************
### .addTransport(transp[, callback])
Add a transportation of RPC messaging to freebird. Please refer to [freebird-transport](https://github.com/freebirdjs/freebird-transport) module for more details.  
  
**Arguments:**  

1. `transp` (_Object_): The instance of transportation.  
2. `callback` (_Function_): `function (err) {}`.  

**Returns:**  

* none

**Examples:**  
  
```js
var fbirdRPC = require('freebird-rpc');

freebird.addTransport(fbirdRPC, function (err) {
    if (err)
        console.log(err);
});
```

<a name="API_start"></a>
<br />
********************************************
### .start([callback])
Start the freebird server.  
  
**Arguments:**  

1. `callback` (_Function_): `function (err) {}`. Get called after started.  

**Returns:**  

* _none_  

**Examples:**  
  
```js
freebird.start(function (err) {
    if (!err)
        console.log('freebird is up');
    else
        console.log(err);
});
```

<a name="API_stop"></a>
<br />
********************************************
### .stop([callback])
Stop the freebird server.  
  
**Arguments:**  

1. `callback` (_Function_): `function (err) {}`. Get called after stopped.  

**Returns:**  

* _none_  

**Examples:**  
  
```js
nc.stop(function (err) {
    if (!err)
        console.log('freebird is down');
    else
        console.log(err);
});
```

<a name="API_reset"></a>
<br />
********************************************
### .reset(mode[, callback])
Reset the freebird server.  
  
**Arguments:**  

1. `mode` (_Number_): `0` for a soft reset and `1` for a hard reset.  
2. `callback` (_Function_): `function (err) {}`. Get called after reset is applied. When freebird restarted, a `'ready'` event will be fired.  

**Returns:**  

* _none_  

**Examples:**  
  
```js
freebird.on('ready', function () {
    console.log('freebird is ready');
});

freebird.reset(0, function (err) {
    if (!err)
        console.log('freebird starts to run its reset procedure');
    else
        console.log(err);
});
```

<a name="API_permitJoin"></a>
<br />
********************************************
### .permitJoin(duration[, callback])
Let the freebird allow devices to join the network.  
  
**Arguments:**  

1. `duration` (_Number_): Duration in seconds for allowing devices to join the network. Set it to `0` can immediately close the admission.  
2. `callback` (_Function_): `function (err, timeLeft) {}`. Get called when freebird starts/stops to permit joining, where `timeLeft` is a number that indicates time left for device joining in seconds, e.g., 180.  

**Returns:**  

* _none_  

**Examples:**  
  
```js
freebird.permitJoin(180, function (err, timeLeft) {
    if (!err)
        console.log(timeLeft);  // 180
});

freebird.permitJoin(0, function (err, timeLeft) {
    if (!err)
        console.log(timeLeft);  // 0
});
```

<a name="API_remove"></a>
<br />
********************************************
### .remove(ncName, permAddr, callback)
Remove a remote device from the network.  

**Arguments:**  

1. `ncName` (_String_): Netcore name.  
2. `permAddr` (_String_): Permanent address of the device to remove.  
3. `callback` (_Function_): `function (err, permAddr) {}`. Get called after device removed, where `permAddr` is permananet address of that device.  

**Returns:**  

* _none_  

**Examples:**  
  
```js
freebird.remove('mqtt-core', '00:0c:29:ff:ed:7c', function (err, permAddr) {
    if (!err)
        console.log(permAddr);  // 00:0c:29:ff:ed:7c
});
```

<a name="API_ban"></a>
<br />
********************************************
### .ban(ncName, permAddr, callback)
Ban a device from the network. Once a device is banned, it can never join the network unless you unban it.
  
**Arguments:**  

1. `ncName` (_String_): Netcore name.  
2. `permAddr` (_String_): Permanent address of the device to ban.  
3. `callback` (_Function_): `function (err, permAddr) {}`. Get called after device banned, where `permAddr` is permananet address of that device.  

**Returns:**  

* _none_  

**Examples:**  
  
```js
freebird.ban('mqtt-core', '00:0c:29:ff:ed:7c', function (err, permAddr) {
    if (!err)
        console.log(permAddr);  // 00:0c:29:ff:ed:7c
});
```

<a name="API_unban"></a>
<br />
********************************************
### .unban(ncName, permAddr, callback)
Unban a device.  
  
**Arguments:**  

1. `ncName` (_String_): Netcore name.  
2. `permAddr` (_String_): Permanent address of the device to ban.  
3. `callback` (_Function_): `function (err, permAddr) {}`. Get called after device unbanned, where `permAddr` is permananet address of that device.  

**Returns:**  

* _none_  

**Examples:**  
  
```js
freebird.unban('mqtt-core', '00:0c:29:ff:ed:7c', function (err, permAddr) {
    if (!err)
        console.log(permAddr);  // 00:0c:29:ff:ed:7c
});
```

<a name="API_ping"></a>
<br />
********************************************
### .ping(ncName, permAddr, callback)
Ping a remote device.  

**Arguments:**  

1. `ncName` (_String_): Netcore name.  
2. `permAddr` (_String_): Permanent address of the device to ping.  
3. `callback` (_Function_): `function (err, time) {}`. Get called after ping response comes back, where `time` is the round-trip time in milliseconds, e.g., 16.  


**Returns:**  

* _none_  

**Examples:**  
  
```js
freebird.ping('mqtt-core', '00:0c:29:ff:ed:7c', function (err, time) {
    if (!err)
        console.log(time);  // 42
});
```

<a name="API_maintain"></a>
<br />
********************************************
### .maintain([ncName,][callback])
Maintain the machine network. This will re-sync the remote devices and gadgets.  
  
**Arguments:**  

1. `ncName` (_String_): Optional. If `ncName` is given, only the corresponding sub-network controlled by the netcore will be maintained. If `ncName` is not given, all sub-networks will be maintained.  
2. `callback` (_Function_): `function (err) {}`. Optional. Get called after maintenannce starts.  

**Returns:**  

* _none_  

**Examples:**  
  
```js
freebird.maintain('mqtt-core', function (err) {
    if (!err)
        console.log('Starts to maintaining the MQTT machine network');
});

freebird.maintain();    // Maintain all ub-networks
```

********************************************
## Events

* Event: 'error'
    - data: `{}`

* Event: 'netReady'
    - data: `{ netcore: 'xxx' }`

* Event: 'permitJoin'
    - data: `{ netcore: 'xxx', timeLeft: 180 }`

* Event: 'started'
    - data: `{ netcore: 'xxx' }`

* Event: 'stopped'
    - data: `{ netcore: 'xxx' }`

* Event: 'enabled'
    - data: `{ netcore: 'xxx' }`

* Event: 'disabled'
    - data: `{ netcore: 'xxx' }`

* Event: 'netChanged'
    - data: `{ netcore: 'xxx', dev: 3, data: delta }`
    - data: `{ netcore: 'xxx', gad: 7, data: delta }`


'netChanged',
'statusChanged',
'devPropsChanged',
'devAttrsChanged',
'panelChanged',
'gadPropsChanged',
'gadAttrsChanged',
'devIncoming',
'devLeaving',
'devReporting',
'bannedDevIncoming',
'bannedDevReporting',
'gadIncoming',
'gadLeaving',
'gadReporting',
'bannedGadIncoming',
'bannedGadReporting'