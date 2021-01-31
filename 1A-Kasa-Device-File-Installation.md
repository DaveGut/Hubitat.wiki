# Installing the Kasa Devices Applications and Driver Files

## HPM Data
* Package Name: Kasa Devices Integration
* Category: Integrations
* Tags: LAN, Lights & Switches



Installing the Application and Driver Files into Hubitat Environment
Before you begin

Before beginning the file installation, complete the following steps:

    Install the Kasa Devices. Install the devices using the Manufacturer's instructions and the Kasa Application.

    Assign Static IP Address: For each device, assign a Static (or Reserved) IP address on your LAN. This precludes the IP from being changed and causing communications problems.

Installing the files

    Device Drivers: Install the device drivers (inks below) for your devices in accordance with the Hubitat Instructions at: HE Driver Installation. The driver file links are contained below:
        HS100, HS103, HS105, HS200, HS210, KP100: https://raw.githubusercontent.com/DaveGut/HubitatActive/master/KasaDevices/DeviceDrivers/Plug-Switch.groovy
        HS110: https://raw.githubusercontent.com/DaveGut/HubitatActive/master/KasaDevices/DeviceDrivers/EM-Plug.groovy
        KP200, HS107, KP303, KP400: https://raw.githubusercontent.com/DaveGut/HubitatActive/master/KasaDevices/DeviceDrivers/Multi-Plug.groovy
        HS300: https://raw.githubusercontent.com/DaveGut/HubitatActive/master/KasaDevices/DeviceDrivers/EM-Multi-Plug.groovy
        HS220: https://raw.githubusercontent.com/DaveGut/HubitatActive/master/KasaDevices/DeviceDrivers/DimmingSwitch.groovy
        KB100, LB100, LB110, KL110, LB200, KL50, KL60: https://raw.githubusercontent.com/DaveGut/HubitatActive/master/KasaDevices/DeviceDrivers/WhiteBulb.groovy
        LB120, KL120: https://raw.githubusercontent.com/DaveGut/HubitatActive/master/KasaDevices/DeviceDrivers/CTBulb.groovy
        KB130, LB130, KL130, LB230: https://raw.githubusercontent.com/DaveGut/HubitatActive/master/KasaDevices/DeviceDrivers/ColorBulb.groovy

    Application File: (This step is not required for a Manual Installation.) Install the application file in accordance with the Hubitat Instructions at: HE Application Installation completing steps 1 through 5 only. Application file: https://raw.githubusercontent.com/DaveGut/HubitatActive/master/KasaDevices/Application/KasaIntegrationApp.groovy

Next:

    Manual Installation: Provides a stand-alone install for each device. Does not have any automated IP address recovery. Link: Manual Installation
    Integrated Installation: Uses the Application in a parent-child relationship. Proides for an automated IP address recovery. Link: Hubitat Application Installation
