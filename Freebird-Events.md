</br>

Freebird events


<a name="Constructor"></a>
**System Ready and Error**
* ['ready'](#API_Freebird) &nbsp;&nbsp; Create a server instance of the Freebird class.
* ['error'](#API_Freebird) &nbsp;&nbsp; Create a server instance of the Freebird class.

<a name="BasicMethods"></a>
**Network Notifications**
* ['ncEnabled'](#API_findById) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Find a netcore by name, or find a device/gadget by id.
* ['ncDisabled'](#API_findByNet) &nbsp; &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Find a netcore, a device, or a gadget by network parameters.
* ['ncStarted'](#API_filter) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Returns an array of netcores, devices, or gadgets you finding for.
* ['ncStopped'](#API_addTransport) &nbsp;&nbsp; Add a transportation of RPC messaging to freebird.
* ['ncPermitJoin'](#API_addTransport) &nbsp;&nbsp; Add a transportation of RPC messaging to freebird.

<a name="NetworkMgmt"></a>
**Device Notifications**
* ['devIncoming'](#API_start) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Start the freebird server.
* ['devLeaving'](#API_stop) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Stop the freebird server.
* ['devReporting'](#API_reset) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Reset the freebird server.
* ['devNetChanged'](#API_permitJoin) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Let the freebird allow devices to join the network.
* ['devStatusChanged'](#API_remove) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Remove a remote device from the network.
* ['devPropsChanged'](#API_ban) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Ban a device from the network.
* ['devAttrsChanged'](#API_unban) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Unban a device.

<a name="RemoteDevice"></a>
**Gadget Notifications**
* ['gadIncoming'](#API_start) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Start the freebird server.
* ['gadLeaving'](#API_stop) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Stop the freebird server.
* ['gadReporting'](#API_reset) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Reset the freebird server.
* ['gadPanelChanged'](#API_permitJoin) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Let the freebird allow devices to join the network.
* ['gadPropsChanged'](#API_remove) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Remove a remote device from the network.
* ['gadAttrsChanged'](#API_ban) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Ban a device from the network.

<a name="Banned_Activities"></a>
**Banned Activities**
* ['bannedDevIncoming'](#API_start) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Start the freebird server.
* ['bannedDevReporting'](#API_stop) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Stop the freebird server.
* ['bannedGadIncoming'](#API_reset) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Reset the freebird server.
* ['bannedGadReporting'](#API_permitJoin) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Let the freebird allow devices to join the network.

</br>


## Events

Event Listener: `function (msg) { ... }`

* Event: 'error'
    - Emitted when freebird occurs error
    - msg: `error object`

* Event: 'ready'
    - Emitted when freebird is ready
    - msg: `{ netcore: 'mqtt-core' }`

* Event: 'ncEnabled'
    - Emitted when a netcore is enabled
    - msg: `{ ncName: 'mqtt-core' }`

* Event: 'ncDisabled'
    - Emitted when a netcore is disabled
    - msg: `{ ncName: 'mqtt-core' }`

* Event: 'ncStarted'
    - Emitted when a netcore is started
    - msg: `{ ncName: 'mqtt-core' }`

* Event: 'ncStopped'
    - Emitted when a netcore is stopped
    - msg: `{ ncName: 'mqtt-core' }`

* Event: 'ncPermitJoin'
    - Emitted when a netcore is now allowing or disallowing devices to join the network, where `timeLeft` is number of seconds left to allow devices to join the network. 
    - msg: `{ ncName: 'mqtt-core', timeLeft: 60 }`

* Event: 'devIncoming'
    - Emitted when a new device is incoming
    - msg: `{ ncName: 'mqtt-core', permAddr: '00:0c:29:ff:ed:7c', id: 5, device: device }`

* Event: 'devLeaving'
    - Emitted when a device is leaving
    - msg: `{ ncName: 'mqtt-core', permAddr: '00:0c:29:ff:ed:7c', id: 5 }`

* Event: 'devReporting'
    - Emitted when a report message of certain attribute(s) on a device is coming. `data` property is partial changes of [devAttrsObj](#devAttrsObj)
    - msg: `{ ncName: 'mqtt-core', permAddr: '00:0c:29:ff:ed:7c', id: 5, data: devAttrs }`

* Event: 'devNetChanged'
    - Emitted when network information of a device has changed. `data` property is partial changes of [netInfoObj](#netInfoObj), _data property is the old [netInfoObj](#netInfoObj) value that before changed 
    - msg: `{ ncName: 'mqtt-core', permAddr: '00:0c:29:ff:ed:7c', id: 5, data: netInfoObj, _data: oldValue }`

* Event: 'devStatusChanged'
    - Emitted when status of a device has changed. The status can be 'online', 'sleep', 'offline', and 'unknown'.
    - msg: `{ ncName: 'mqtt-core', permAddr: '00:0c:29:ff:ed:7c', id: 5, data: 'offline' }`

* Event: 'devPropsChanged'
    - Emitted when meta-property(ies) of a device has changed. `data` property is partial changes of [devPropsObj](#netInfoObj), _data property is the old [devPropsObj](#netInfoObj) value that before changed 
    - msg: `{ ncName: 'mqtt-core', permAddr: '00:0c:29:ff:ed:7c', id: 5, data: delta, _data: oldValue }`

* Event: 'devAttrsChanged'
    - Emitted when attribute(s) on a device has changed. `data` property is partial changes of [devAttrsObj](#devAttrsObj), _data property is the old [devAttrsObj](#devAttrsObj) value that before changed 
    - msg: `{ ncName: 'mqtt-core', permAddr: '00:0c:29:ff:ed:7c', id: 5, data: delta, _data: oldValue }`

* Event: 'gadIncoming'
    - Emitted when a new gadget is incoming
    - msg: `{ ncName: 'mqtt-core', permAddr: '00:0c:29:ff:ed:7c', auxId: 'magnetometer/0', id: 5, gadget: gadget }`

* Event: 'gadLeaving'
    - Emitted when a gadget is leaving
    - msg: `{ ncName: 'mqtt-core', permAddr: '00:0c:29:ff:ed:7c', auxId: 'magnetometer/0', id: 5 }`

* Event: 'gadReporting'
    - Emitted when a report message of certain attribute(s) on a gadget is coming. `data` property is partial changes of [gadAttrsObj](#gadAttrsObj)
    - msg: `{ ncName: 'mqtt-core', permAddr: '00:0c:29:ff:ed:7c', auxId: 'magnetometer/0', id: 5, data: delta }`

* Event: 'gadPanelChanged'
    - Emitted when panel information of a gadget has changed. `data` property is partial changes of [panelInfoObj](#panelInfoObj), _data property is the old [panelInfoObj](#panelInfoObj) value that before changed 
    - msg: `{ ncName: 'mqtt-core', permAddr: '00:0c:29:ff:ed:7c', auxId: 'magnetometer/0', id: 5, data: delta, _delta: oldVal }`

* Event: 'gadPropsChanged'
    - Emitted when meta-property(ies) of a gadget has changed. `data` property is partial changes of [gadPropsObj](#gadPropsObj), _data property is the old [gadPropsObj](#gadPropsObj) value that before changed 
    - msg: `{ ncName: 'mqtt-core', permAddr: '00:0c:29:ff:ed:7c', auxId: 'magnetometer/0', id: 5, data: delta, _delta: oldVal }`

* Event: 'gadAttrsChanged'
    - Emitted when attribue(s) on a gadget has changed. `data` property is partial changes of [gadAttrsObj](#gadAttrsObj), _data property is the old [gadAttrsObj](#gadAttrsObj) value that before changed 
    - msg: `{ ncName: 'mqtt-core', permAddr: '00:0c:29:ff:ed:7c', auxId: 'magnetometer/0', id: 5, data: delta }`

* Event: 'bannedDevIncoming'
    - Emitted when a banned device is trying to join the network
    - msg: `{ ncName: 'mqtt-core', permAddr: '00:0c:29:ff:ed:7c' }`

* Event: 'bannedDevReporting'
    - Emitted when a banned device is trying to report its attributes
    - msg: `{ ncName: 'mqtt-core', permAddr: '00:0c:29:ff:ed:7c' }`

* Event: 'bannedGadIncoming'  
    - Emitted when a banned gadget is trying to join the network  
    - msg: `{ ncName: 'mqtt-core', permAddr: '00:0c:29:ff:ed:7c', auxId: 'magnetometer/0' }`  

* Event: 'bannedGadReporting'  
    - Emitted when a banned gadget is trying to report its attributes
    - msg: `{ ncName: 'mqtt-core', permAddr: '00:0c:29:ff:ed:7c', auxId: 'magnetometer/0' }`

</br>
