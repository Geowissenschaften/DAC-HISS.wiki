# Coordinate System:

* right-handed
* +X Direction of Beam
* +Z Up (Gravity)

threfore:

+Y Direction of Microscope Stage

![coordinate-system](images/coordinate-system.png)


# Hardware Setup
## Collimator

### [Motorized Pitch and Yaw Platform](https://www.thorlabs.com/newgrouppage9.cfm?objectgroup_id=9632)
- [ ] driver ready
* Phi - [KDC101 - K-Cube Brushed DC Servo Motor Controller]( https://www.thorlabs.com/thorproduct.cfm?partnumber=KDC101)
* Theta - [KDC101 - K-Cube Brushed DC Servo Motor Controller]( https://www.thorlabs.com/thorproduct.cfm?partnumber=KDC101)
* USB controlled
* [Stages control basics — pylablib 1.4.1 documentation](https://pylablib.readthedocs.io/en/latest/devices/stages_basics.html#stages-basics)

### X-Y Axis
- [ ] driver ready
* DC Motor via DAQ controlled by LabVIEW at the moment.
* Rebuild planned.

## DAC stage

### [XYZA Axis Controller](https://www.xhuber.com/en/products/3-control/smc-9300/)
- [ ] driver ready
* Network controlled.

## Raman stage

### [XYZ Axis Controller](https://www.prior.com/de/product/proscan-h31-controller)
- [ ] driver ready
* USB controlled.

### Laser [Sapphire SF NX 532nm](https://www.coherent.com/de/lasers/cw-solid-state/sapphire)
- [ ] driver ready
* Controller: Sapphire SF (FP) NX
* RS232 Controlled

### [iHR 320 Raman Spectrometer](https://www.horiba.com/int/products/detail/action/show/Product/ihr-series-1590/) via [LabSpec 6](https://www.horiba.com/deu/scientific/products/detail/action/show/Product/labspec-6-spectroscopy-suite-software-1843/)
- [ ] driver ready
* [Syncerity Scientific Cameras FI-UV-VIS](https://www.horiba.com/aut/scientific/products/detail/action/show/Product/syncerity-scientific-cameras-1977/)
* https://github.com/ninjamelons/mmapp/tree/main/transmitter/spectrohandler

##  Microscope stage

### [XYZ Axis Controller BSC 203](https://www.thorlabs.com/newgrouppage9.cfm?objectgroup_id=1704)
- [ ] driver ready

* Seriennr 70233194

* Kanal 1: X
  * homing direction X (therefore X is inverted)
* Kanal 2: Y
  * homing direction Y
* Kanal 3: Z
  * homing direction Z
* [2" (50 mm) Motorized Actuators (thorlabs.com)](https://www.thorlabs.com/newgrouppage9.cfm?objectgroup_id=3039&pn=DRV250#9803)
* USB controlled.

### [Microscope camera](https://www.photometrics.com/products/moment-family/moment)
- [ ] driver ready
* Software controlled via USB (specific USB hardware was needed):
* [Ocular](https://www.photometrics.com/products/ocular)
* [PVCam](https://www.photometrics.com/products/pvcam)

## Luminescence Flipper
- [ ] driver ready
* [Motorized Filter Flip Mount](https://www.thorlabs.com/newgrouppage9.cfm?objectgroup_id=3962)
