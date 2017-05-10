**[[Home]]**

**Overview**

* [What is freebird?]()
* [Features]()
* [Installation]()

**APIs**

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

**Events**

* ['ready']()
* ['ncEnabled']()
* ['ncDisabled']()
* ['ncStarted']()
* ['ncStopped']()
* ['ncPermitJoin']()
* ['devIncoming']()
* ['devLeaving']()
* ['devReporting']()
* ['devNetChanged']()
* ['devStatusChanged']()
* ['devPropsChanged']()
* ['devAttrsChanged']()
* ['gadIncoming']()
* ['gadLeaving']()
* ['gadReporting']()
* ['gadPanelChanged']()
* ['gadPropsChanged']()
* ['gadAttrsChanged']()
* ['bannedDevIncoming']()
* ['bannedDevReporting']()
* ['bannedGadIncoming']()
* ['bannedGadReporting']()
* ['error']()


**Advanced Topics**

* [Remote process communication (RPC)]()
* [How to add a transport for RPC]()
* [How to add a plugin]()

**Appendix**

* Device data object format
    - [netInfoObj](https://github.com/freebirdjs/freebird-base/wiki/Data-Object-Formats#netinfoobj-network-information)
    - [devAttrsObj](https://github.com/freebirdjs/freebird-base/wiki/Data-Object-Formats#devattrsobj-attributes-on-the-remote-device)
    - [devPropsObj](https://github.com/freebirdjs/freebird-base/wiki/Data-Object-Formats#devpropsobj-user-defined-properties-on-the-server-side-proxy-device)
* Gadget data object format
    - [panelInfoObj](https://github.com/freebirdjs/freebird-base/wiki/Data-Object-Formats#panelinfoobj-panel-information)
    - [gadAttrsObj](https://github.com/freebirdjs/freebird-base/wiki/Data-Object-Formats#gadattrsobj-attributes-on-the-remote-gadget)
    - [gadPropsObj](https://github.com/freebirdjs/freebird-base/wiki/Data-Object-Formats#gadpropsobj-user-defined-properties-on-the-server-side-proxy-gadget)

