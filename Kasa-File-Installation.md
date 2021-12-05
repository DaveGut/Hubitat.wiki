## Installing the Application and Driver Files into Hubitat Environment

### Before you begin, see: https://github.com/DaveGut/HubitatActive/wiki/Hubitat-App-and-Driver-File-Installation
Before beginning the file installation, complete the following steps:

1. **Install the Kasa Devices**.  Install the devices using the Manufacturer's instructions and the Kasa Application.

1. **Assign Static IP Address**:  For each device, assign a Static (or Reserved) IP address on your LAN.  This precludes the IP from being changed and causing communications problems.

### Installing the files
Note: See section on Generic Hubitat Installation for 
1. **Device Drivers**:  Install the device drivers (inks below) for your devices in accordance with the Hubitat Instructions at: [HE Driver Installation](https://docs.hubitat.com/index.php?title=How_to_Install_Custom_Drivers).  The driver file links are contained below:

    * **Simple Switches/Plug**:  https://raw.githubusercontent.com/DaveGut/HubitatActive/master/KasaDevices/DeviceDrivers/Plug-Switch.groovy
    * **Energy Monitor Plug (Single)**:  https://raw.githubusercontent.com/DaveGut/HubitatActive/master/KasaDevices/DeviceDrivers/EM-Plug.groovy
    * **Multi-plug Outlet or Power Strip**:  https://raw.githubusercontent.com/DaveGut/HubitatActive/master/KasaDevices/DeviceDrivers/Multi-Plug.groovy
    * **Energy Monitor Multi-plug**:  https://raw.githubusercontent.com/DaveGut/HubitatActive/master/KasaDevices/DeviceDrivers/EM-Multi-Plug.groovy
    * **Dimming Switch**:  https://raw.githubusercontent.com/DaveGut/HubitatActive/master/KasaDevices/DeviceDrivers/DimmingSwitch.groovy
    * **Mono (White) Bulb**:  https://raw.githubusercontent.com/DaveGut/HubitatActive/master/KasaDevices/DeviceDrivers/WhiteBulb.groovy
    * **Color Temperature Bulb**:  https://raw.githubusercontent.com/DaveGut/HubitatActive/master/KasaDevices/DeviceDrivers/CTBulb.groovy
    * **Color Bulb**:  https://raw.githubusercontent.com/DaveGut/HubitatActive/master/KasaDevices/DeviceDrivers/ColorBulb.groovy

2. **Application File**:  Install the application file in accordance with the Hubitat Instructions at: [HE Application Installation](https://docs.hubitat.com/index.php?title=How_to_Install_Custom_Apps) _**completing steps 1 through 5 only**_.  Application file: https://raw.githubusercontent.com/DaveGut/HubitatActive/master/KasaDevices/Application/KasaIntegrationApp.groovy

## Next:
* **Manual Installation**:  Provides a stand-alone install for each device.  Does not have any automated IP address recovery.  Link: [Manual Installation](https://github.com/DaveGut/Hubitat-TP-Link-Integration/wiki/2-Device-Manual-Installation)
* **Integrated Installation**:  Uses the Application in a parent-child relationship.  Proides for an automated IP address recovery.  Link:  [Hubitat Application Installation](https://github.com/DaveGut/Hubitat-TP-Link-Integration/wiki/Installing-the-Kasa-Local-Integration-application-into-Hubitat)