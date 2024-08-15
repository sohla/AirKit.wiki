# osc music

This SuperCollider system is designed to manage, process, and visualize data from multiple OSC-enabled devices, likely motion sensors or controllers. At its core, the project creates a dynamic environment where each connected device can have its own "personality" - a set of behaviors and responses to incoming data. This allows for a flexible and extensible system that can adapt to various types of input devices and use cases.

The project features a robust user interface that provides real-time visualization of device data. It includes 2D plots for various data streams and a 3D representation of device orientation. This visual feedback is crucial for understanding the state and movement of connected devices, making it particularly useful for applications in music, interactive art, or motion analysis. The UI also allows for dynamic addition and removal of devices, as well as on-the-fly reloading of device personalities.

A key aspect of the project is its use of a shared "community model" (com) that allows for inter-device communication and global state management. This model, combined with the personality system, enables complex interactions between devices and opens up possibilities for creating intricate, responsive systems. Whether used for generating music based on movement, analyzing motion patterns, or creating interactive installations, this project provides a powerful foundation for exploring the intersection of physical input devices and digital systems.


Features : 
- osc data input
- input device management 
- filtering and analysis of data
- real-time control of synthesis
- dynamic code reloading for fast interaction of ideas
- community based structure (personalities and community)


## wip

- [ ] add sampler to sounds, how to manage shared buffers
- [ ] add AirWare data to model data, explore how to use
- [ ] refactor of model data : device data and personality data



## wish list :

- [ ] dynamic osc API schema loading 