## Installing the Application and Driver Files into Hubitat Environment

1. **Install the Kasa Devices**.  Install the devices using the Manufacturer's instructions and the Kasa Application.

2. **Assign Static IP Address**:  For each device, assign a Static (or Reserved) IP address on your LAN.  This precludes the IP from being changed and causing communications problems.

### Installing the files
1. **File Installation into Hubitat": See the following section of this Wiki: https://github.com/DaveGut/HubitatActive/wiki/Hubitat-App-and-Driver-File-Installation
2. **Device Drivers**:  The driver file links are contained below:

    * **Simple Switches/Plug**:  https://raw.githubusercontent.com/DaveGut/HubitatActive/master/KasaDevices/DeviceDrivers/Plug-Switch.groovy
    * **Energy Monitor Plug (Single)**:  https://raw.githubusercontent.com/DaveGut/HubitatActive/master/KasaDevices/DeviceDrivers/EM-Plug.groovy
    * **Multi-plug Outlet or Power Strip**:  https://raw.githubusercontent.com/DaveGut/HubitatActive/master/KasaDevices/DeviceDrivers/Multi-Plug.groovy
    * **Energy Monitor Multi-plug**:  https://raw.githubusercontent.com/DaveGut/HubitatActive/master/KasaDevices/DeviceDrivers/EM-Multi-Plug.groovy
    * **Dimming Switch**:  https://raw.githubusercontent.com/DaveGut/HubitatActive/master/KasaDevices/DeviceDrivers/DimmingSwitch.groovy
    * **Mono (White) Bulb**:  https://raw.githubusercontent.com/DaveGut/HubitatActive/master/KasaDevices/DeviceDrivers/WhiteBulb.groovy
    * **Color Temperature Bulb**:  https://raw.githubusercontent.com/DaveGut/HubitatActive/master/KasaDevices/DeviceDrivers/CTBulb.groovy
    * **Color Bulb**:  https://raw.githubusercontent.com/DaveGut/HubitatActive/master/KasaDevices/DeviceDrivers/ColorBulb.groovy
    * **Light Strip**:  https://raw.githubusercontent.com/DaveGut/HubitatActive/master/KasaDevices/DeviceDrivers/LightStrip.groovy

2. **Application File**:  https://raw.githubusercontent.com/DaveGut/HubitatActive/master/KasaDevices/Application/KasaIntegrationApp.groovy

## Next:
Installing the Devices through the Application:  
Application Description:  