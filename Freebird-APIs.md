</br>

<a name="Constructor"></a>
**Constructor**
* [new Freebird()](#API_Freebird) &nbsp;&nbsp; Create a server instance of the Freebird class.

<a name="BasicMethods"></a>
**Basic Methods**
* [findById()](#API_findById) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Find a netcore by name, or find a device/gadget by id.
* [findByNet()](#API_findByNet) &nbsp; &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Find a netcore, a device, or a gadget by network parameters.
* [filter()](#API_filter) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Returns an array of netcores, devices, or gadgets you finding for.
* [addTransport()](#API_addTransport) &nbsp;&nbsp; Add a transportation of RPC messaging to freebird.

<a name="NetworkMgmt"></a>
**Network Management**
* [start()](#API_start) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Start the freebird server.
* [stop()](#API_stop) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Stop the freebird server.
* [reset()](#API_reset) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Reset the freebird server.
* [permitJoin()](#API_permitJoin) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Let the freebird allow devices to join the network.
* [remove()](#API_remove) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Remove a remote device from the network.
* [ban()](#API_ban) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Ban a device from the network.
* [unban()](#API_unban) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Unban a device.
* [ping()](#API_ping) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Ping a remote device.
* [maintain()](#API_maintain) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Maintain the machine network.

<a name="RemoteDevice"></a>
**Remote Device Operation**
* [Device Class](https://github.com/freebirdjs/freebird-base/wiki/Device-Class)

<a name="RemoteGadget"></a>
**Remote Gadget Operation**
* [Gadget Class](https://github.com/freebirdjs/freebird-base/wiki/Gadget-Class)

</br>


<a name="API_Freebird"></a>
<br />
********************************************
### new Freebird(netcores[, options])
Create a server instance of the `Freebird` class. This document will use `freebird` to denote the server.

**Arguments:**  

1. `netcores` (_Array_): An array of netcores to register to the freebird server, where each element in the array must be an instance of the `Netcore` class. Currently, there are ready-made netcores of [BLE](https://github.com/freebirdjs/freebird-netcore-ble), [ZigBee](https://github.com/freebirdjs/freebird-netcore-zigbee), [CoAP](https://github.com/freebirdjs/freebird-netcore-coap), [MQTT](https://github.com/freebirdjs/freebird-netcore-mqtt) offered by this project. You can [create your own netcore](https://github.com/freebirdjs/freebird-base/wiki/Workflow) to work with freebird as well.  
2. `options` (_Object_): An optional configuration. This is reserved for future use.  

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

1. `type` (_String_): Only accepts `'netcore'`, `'device'`, or `'gadget'` to find netcores, devices, or gadgets that meet the prediction, respectively.  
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
Add a transportation of RPC messaging to freebird. This project also provides a ready-made websocket transportation [freebird-rpc](https://github.com/freebirdjs/freebird-rpc) for remote client/server communication. The following example shows how to use it with freebird.  
  
**Arguments:**  

1. `transp` (_Object_): The instance of transportation.  
2. `callback` (_Function_): `function (err) {}`.  

**Returns:**  

* none

**Examples:**  
  
```js
var fbRpc = require('freebird-rpc'),
    http = require('http'),
    httpServer,
    rpcServer;

// create the websocket server
httpServer = http.createServer();
httpServer.listen(3000);

rpcServer = fbRpc.createServer(httpServer);

// register it to freebird
freebird.addTransport(rpcServer, function (err) {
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
2. `callback` (_Function_): `function (err) {}`. Get called after reset is applied. When freebird has restarted again, a `'ready'` event will be fired.  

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
  
<br />
  
<br />
