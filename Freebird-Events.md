<br />

<a name="System_Notif"></a>
**System Ready and Error**
* ['ready'](#EVT_ready) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Emitted when freebird is ready.
* ['error'](#EVT_error) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Emitted when error occurs.

<a name="Network_Notif"></a>
**Network Notifications**
* ['ncEnabled'](#EVT_ncEnabled) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Emitted when a netcore is enabled.
* ['ncDisabled'](#EVT_ncDisabled) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Emitted when a netcore is disabled.
* ['ncStarted'](#EVT_ncStarted) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Emitted when a netcore is started.
* ['ncStopped'](#EVT_ncStopped) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Emitted when a netcore is stopped.
* ['ncPermitJoin'](#EVT_ncPermitJoin) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Emitted when a netcore is (dis)allowing devices joining.

<a name="Device_Notif"></a>
**Device Notifications**
* ['devIncoming'](#EVT_devIncoming) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Emitted when a new device is incoming.
* ['devLeaving'](#EVT_devLeaving) &nbsp; &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Emitted when a device is leaving.
* ['devReporting'](#EVT_devReporting) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Emitted when a report message of device attribute(s) is coming. 
* ['devNetChanged'](#EVT_devNetChanged) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Emitted when network information of a device has changed. 
* ['devStatusChanged'](#EVT_devStatusChanged) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Emitted when status of a device has changed. 
* ['devPropsChanged'](#EVT_devPropsChanged) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Emitted when meta-property(ies) of a device has changed. 
* ['devAttrsChanged'](#EVT_devAttrsChanged) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Emitted when attribute(s) on a device has changed.

<a name="Gadget_Notif"></a>
**Gadget Notifications**
* ['gadIncoming'](#EVT_gadIncoming) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Emitted when a new gadget is incoming.
* ['gadLeaving'](#EVT_gadLeaving) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Emitted when a gadget is leaving.
* ['gadReporting'](#EVT_gadReporting) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Emitted when a report message of gadget attribute(s) is coming. 
* ['gadPanelChanged'](#EVT_gadPanelChanged) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Emitted when panel information of a gadget has changed. 
* ['gadPropsChanged'](#EVT_gadPropsChanged) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Emitted when meta-property(ies) of a gadget has changed. 
* ['gadAttrsChanged'](#EVT_gadAttrsChanged) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Emitted when attribue(s) on a gadget has changed. 

<a name="Banned_Activities"></a>
**Banned Activities**
* ['bannedDevIncoming'](#EVT_bannedDevIncoming) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Emitted when a banned device is trying to join the network.
* ['bannedDevReporting'](#EVT_bannedDevReporting) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Emitted when a banned device is trying to report its attributes.
* ['bannedGadIncoming'](#EVT_bannedGadIncoming) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Emitted when a banned gadget is trying to join the network.
* ['bannedGadReporting'](#EVT_bannedGadReporting) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Emitted when a banned gadget is trying to report its attributes.

</br>


<a name="EVT_ready"></a>
<br />
********************************************
### Event: 'ready'
Emitted when freebird is ready.
  
**Listener:** `function (msg) {}`

```js
freebird.on('ready', function (msg) {
    // ...
});
```

**Listener Arguments:**

1. `msg` (_Object_): `{ netcore: 'mqtt-core' }`


<a name="EVT_error"></a>
<br />
********************************************
### Event: 'error'
Emitted when freebird error occurs.
  
**Listener:** `function (err) {}`

```js
freebird.on('error', function (err) {
    // ...
});
```

**Listener Arguments:**

1. `err` (_Object_): An error object


<a name="EVT_ncEnabled"></a>
<br />
********************************************
### Event: 'ncEnabled'
Emitted when a netcore is enabled.
  
**Listener:** `function (msg) {}`

```js
freebird.on('ncEnabled', function (msg) {
    // ...
});
```

**Listener Arguments:**

1. `msg` (_Object_): `{ ncName: 'mqtt-core' }`


<a name="EVT_ncDisabled"></a>
<br />
********************************************
### Event: 'ncDisabled'
Emitted when a netcore is disabled.
  
**Listener:** `function (msg) {}`

```js
freebird.on('ncDisabled', function (msg) {
    // ...
});
```

**Listener Arguments:**

1. `msg` (_Object_): `{ ncName: 'mqtt-core' }`


<a name="EVT_ncStarted"></a>
<br />
********************************************
### Event: 'ncStarted'
Emitted when a netcore is started.
  
**Listener:** `function (msg) {}`

```js
freebird.on('ncStarted', function (msg) {
    // ...
});
```

**Listener Arguments:**

1. `msg` (_Object_): `{ ncName: 'mqtt-core' }`


<a name="EVT_ncStopped"></a>
<br />
********************************************
### Event: 'ncStopped'
Emitted when a netcore is stopped.
  
**Listener:** `function (msg) {}`

```js
freebird.on('ncStopped', function (msg) {
    // ...
});
```

**Listener Arguments:**

1. `msg` (_Object_): `{ ncName: 'mqtt-core' }`


<a name="EVT_ncPermitJoin"></a>
<br />
********************************************
### Event: 'ncPermitJoin'
Emitted when a netcore is now allowing or disallowing devices to join the network, where `timeLeft` is number of seconds left to allow devices to join the network. 
  
**Listener:** `function (msg) {}`

```js
freebird.on('ncPermitJoin', function (msg) {
    // ...
});
```

**Listener Arguments:**

1. `msg` (_Object_): `{ ncName: 'mqtt-core', timeLeft: 60 }`


<a name="EVT_devIncoming"></a>
<br />
********************************************
### Event: 'devIncoming'
Emitted when a new device is incoming. 
  
**Listener:** `function (msg) {}`

```js
freebird.on('devIncoming', function (msg) {
    // ...
});
```

**Listener Arguments:**

1. `msg` (_Object_): `{ ncName: 'mqtt-core', permAddr: '00:0c:29:ff:ed:7c', id: 5, device: device }`


<a name="EVT_devLeaving"></a>
<br />
********************************************
### Event: 'devLeaving'
Emitted when a device is leaving. 
  
**Listener:** `function (msg) {}`

```js
freebird.on('devIncoming', function (msg) {
    // ...
});
```

**Listener Arguments:**

1. `msg` (_Object_): `{ ncName: 'mqtt-core', permAddr: '00:0c:29:ff:ed:7c', id: 5 }`



<a name="EVT_devReporting"></a>
<br />
********************************************
### Event: 'devReporting'
Emitted when a report message of certain attribute(s) on a device is coming. `data` property is partial changes of [devAttrsObj](https://github.com/freebirdjs/freebird-base/wiki/Data-Object-Formats#devattrsobj-attributes-on-the-remote-device)
  
**Listener:** `function (msg) {}`

```js
freebird.on('devReporting', function (msg) {
    // ...
});
```

**Listener Arguments:**

1. `msg` (_Object_): `{ ncName: 'mqtt-core', permAddr: '00:0c:29:ff:ed:7c', id: 5, data: devAttrs }`


<a name="EVT_devNetChanged"></a>
<br />
********************************************
### Event: 'devNetChanged'
Emitted when network information of a device has changed. `data` property is partial changes of [netInfoObj](https://github.com/freebirdjs/freebird-base/wiki/Data-Object-Formats#netinfoobj-network-information), _data property is the old [netInfoObj](https://github.com/freebirdjs/freebird-base/wiki/Data-Object-Formats#netinfoobj-network-information) value that before changed.
  
**Listener:** `function (msg) {}`

```js
freebird.on('devNetChanged', function (msg) {
    // ...
});
```

**Listener Arguments:**

1. `msg` (_Object_): `{ ncName: 'mqtt-core', permAddr: '00:0c:29:ff:ed:7c', id: 5, data: netInfoObj, _data: oldValue }`


<a name="EVT_devStatusChanged"></a>
<br />
********************************************
### Event: 'devStatusChanged'
Emitted when status of a device has changed. The status can be 'online', 'sleep', 'offline', and 'unknown'.
  
**Listener:** `function (msg) {}`

```js
freebird.on('devStatusChanged', function (msg) {
    // ...
});
```

**Listener Arguments:**

1. `msg` (_Object_): `{ ncName: 'mqtt-core', permAddr: '00:0c:29:ff:ed:7c', id: 5, data: 'offline' }`


<a name="EVT_devPropsChanged"></a>
<br />
********************************************
### Event: 'devPropsChanged'
Emitted when meta-property(ies) of a device has changed. `data` property is partial changes of [devPropsObj](https://github.com/freebirdjs/freebird-base/wiki/Data-Object-Formats#devpropsobj-user-defined-properties-on-the-server-side-proxy-device), _data property is the old [devPropsObj](https://github.com/freebirdjs/freebird-base/wiki/Data-Object-Formats#devpropsobj-user-defined-properties-on-the-server-side-proxy-device) value that before changed.
  
**Listener:** `function (msg) {}`

```js
freebird.on('devPropsChanged', function (msg) {
    // ...
});
```

**Listener Arguments:**

1. `msg` (_Object_): `{ ncName: 'mqtt-core', permAddr: '00:0c:29:ff:ed:7c', id: 5, data: delta, _data: oldValue }`


<a name="EVT_devAttrsChanged"></a>
<br />
********************************************
### Event: 'devAttrsChanged'
Emitted when attribute(s) on a device has changed. `data` property is partial changes of [devAttrsObj](https://github.com/freebirdjs/freebird-base/wiki/Data-Object-Formats#devattrsobj-attributes-on-the-remote-device), _data property is the old [devAttrsObj](https://github.com/freebirdjs/freebird-base/wiki/Data-Object-Formats#devattrsobj-attributes-on-the-remote-device) value that before changed.
  
**Listener:** `function (msg) {}`

```js
freebird.on('devAttrsChanged', function (msg) {
    // ...
});
```

**Listener Arguments:**

1. `msg` (_Object_): `{ ncName: 'mqtt-core', permAddr: '00:0c:29:ff:ed:7c', id: 5, data: delta, _data: oldValue }`


<a name="EVT_gadIncoming"></a>
<br />
********************************************
### Event: 'gadIncoming'
Emitted when a new gadget is incoming.
  
**Listener:** `function (msg) {}`

```js
freebird.on('gadIncoming', function (msg) {
    // ...
});
```

**Listener Arguments:**

1. `msg` (_Object_): `{ ncName: 'mqtt-core', permAddr: '00:0c:29:ff:ed:7c', auxId: 'magnetometer/0', id: 5, gadget: gadget }`


<a name="EVT_gadLeaving"></a>
<br />
********************************************
### Event: 'gadLeaving'
Emitted when a gadget is leaving.

**Listener:** `function (msg) {}`

```js
freebird.on('gadLeaving', function (msg) {
    // ...
});
```

**Listener Arguments:**

1. `msg` (_Object_): `{ ncName: 'mqtt-core', permAddr: '00:0c:29:ff:ed:7c', auxId: 'magnetometer/0', id: 5 }`


<a name="EVT_gadReporting"></a>
<br />
********************************************
### Event: 'gadReporting'
Emitted when a report message of certain attribute(s) on a gadget is coming. `data` property is partial changes of [gadAttrsObj](https://github.com/freebirdjs/freebird-base/wiki/Data-Object-Formats#gadattrsobj-attributes-on-the-remote-gadget).
  
**Listener:** `function (msg) {}`

```js
freebird.on('gadReporting', function (msg) {
    // ...
});
```

**Listener Arguments:**

1. `msg` (_Object_): `{ ncName: 'mqtt-core', permAddr: '00:0c:29:ff:ed:7c', auxId: 'magnetometer/0', id: 5, data: delta }`


<a name="EVT_gadPanelChanged"></a>
<br />
********************************************
### Event: 'gadPanelChanged'
Emitted when panel information of a gadget has changed. `data` property is partial changes of [panelInfoObj](https://github.com/freebirdjs/freebird-base/wiki/Data-Object-Formats#panelinfoobj-panel-information), _data property is the old [panelInfoObj](https://github.com/freebirdjs/freebird-base/wiki/Data-Object-Formats#panelinfoobj-panel-information) value that before changed.
  
**Listener:** `function (msg) {}`

```js
freebird.on('gadPanelChanged', function (msg) {
    // ...
});
```

**Listener Arguments:**

1. `msg` (_Object_): `{ ncName: 'mqtt-core', permAddr: '00:0c:29:ff:ed:7c', auxId: 'magnetometer/0', id: 5, data: delta, _delta: oldVal }`


<a name="EVT_gadPropsChanged"></a>
<br />
********************************************
### Event: 'gadPropsChanged'
Emitted when meta-property(ies) of a gadget has changed. `data` property is partial changes of [gadPropsObj](https://github.com/freebirdjs/freebird-base/wiki/Data-Object-Formats#gadpropsobj-user-defined-properties-on-the-server-side-proxy-gadget), _data property is the old [gadPropsObj](https://github.com/freebirdjs/freebird-base/wiki/Data-Object-Formats#gadpropsobj-user-defined-properties-on-the-server-side-proxy-gadget) value that before changed.
  
**Listener:** `function (msg) {}`

```js
freebird.on('gadPropsChanged', function (msg) {
    // ...
});
```

**Listener Arguments:**

1. `msg` (_Object_): `{ ncName: 'mqtt-core', permAddr: '00:0c:29:ff:ed:7c', auxId: 'magnetometer/0', id: 5, data: delta, _delta: oldVal }`


<a name="EVT_gadAttrsChanged"></a>
<br />
********************************************
### Event: 'gadAttrsChanged'
Emitted when attribue(s) on a gadget has changed. `data` property is partial changes of [gadAttrsObj](https://github.com/freebirdjs/freebird-base/wiki/Data-Object-Formats#gadattrsobj-attributes-on-the-remote-gadget), _data property is the old [gadAttrsObj](https://github.com/freebirdjs/freebird-base/wiki/Data-Object-Formats#gadattrsobj-attributes-on-the-remote-gadget) value that before changed.
  
**Listener:** `function (msg) {}`

```js
freebird.on('gadAttrsChanged', function (msg) {
    // ...
});
```

**Listener Arguments:**

1. `msg` (_Object_): `{ ncName: 'mqtt-core', permAddr: '00:0c:29:ff:ed:7c', auxId: 'magnetometer/0', id: 5, data: delta }`


<a name="EVT_bannedDevIncoming"></a>
<br />
********************************************
### Event: 'bannedDevIncoming'
Emitted when a banned device is trying to join the network.

**Listener:** `function (msg) {}`

```js
freebird.on('bannedDevIncoming', function (msg) {
    // ...
});
```

**Listener Arguments:**

1. `msg` (_Object_): `{ ncName: 'mqtt-core', permAddr: '00:0c:29:ff:ed:7c' }`



<a name="EVT_bannedDevReporting"></a>
<br />
********************************************
### Event: 'bannedDevReporting'
Emitted when a banned device is trying to report its attributes.
  
**Listener:** `function (msg) {}`

```js
freebird.on('bannedDevReporting', function (msg) {
    // ...
});
```

**Listener Arguments:**

1. `msg` (_Object_): `{ ncName: 'mqtt-core', permAddr: '00:0c:29:ff:ed:7c' }`


<a name="EVT_bannedGadIncoming"></a>
<br />
********************************************
### Event: 'bannedGadIncoming'
Emitted when a banned gadget is trying to join the network.
  
**Listener:** `function (msg) {}`

```js
freebird.on('bannedGadIncoming', function (msg) {
    // ...
});
```

**Listener Arguments:**

1. `msg` (_Object_): `{ ncName: 'mqtt-core', permAddr: '00:0c:29:ff:ed:7c', auxId: 'magnetometer/0' }`


<a name="EVT_bannedGadReporting"></a>
<br />
********************************************
### Event: 'bannedGadReporting'
Emitted when a banned gadget is trying to report its attributes.
  
**Listener:** `function (msg) {}`

```js
freebird.on('bannedGadReporting', function (msg) {
    // ...
});
```

**Listener Arguments:**

1. `msg` (_Object_): `{ ncName: 'mqtt-core', permAddr: '00:0c:29:ff:ed:7c', auxId: 'magnetometer/0' }`


<br />
  
<br />

