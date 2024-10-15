# osc music

supercollider tool for exploring 
- osc data input
- input device management 
- filtering and analysis of data
- real-time control of synthesis
- dynamic code reloading for fast interaction of ideas
- community based structure (personalities and community)

## research

- [ ] multi-client (sclang) to server. each rpi runs client code, sends synths to remote server and patterns. need to control server and all the nodes for stuck notes. complicated?

## new featues

- [ ] auto connect to MAC address devices (using a configuration file) only listens for specific devices and connects them to a list of patches. Refactor : loadPersonalityList and names. Use Device model?
- [ ] build new UI for performace 
- [ ] test SSH into each of the devices for remote control
- [ ] fade In/Out of patterns
- [ ] hard code mappings from devices to rpi (using MAC address) only responds to specfic device. If a new device is needed, need to change the score first and then reload it.
- [ ] ordered list of scores 
- [ ] score has device :
    - MAC address
    - name
    - list of patches
    - 




## wip

- [x] add sampler to sounds
- [x] add AirWare data to model data, explore how to use

- [ ] fix sync bug : some synths will not load
- [ ] remove all unneeded code 
- [ ] simplify 3d drawing
- [ ] use of Ndef 
- [ ] how to manage shared buffers : cause of buffer bug
- [ ] refactor of model data : device data and personality data : move data over to ControlBus or Buffers





## wish list :

- [ ] dynamic osc API schema loading 