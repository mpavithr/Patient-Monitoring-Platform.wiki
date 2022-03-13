# Device Module

## Registering Devices

Patient Data is recorded from devices that are registered with the system. Devices must be registered and each device when registered will be assigned a unique indentifier assigned to the system. Administrator users can use the REST API (device_module_RESTAPI.py) to register devices by using device/POST which will then enter a new device entry into the device database. Every new entry in the device database can be identified by a unique identifier called the device_id. 

### Device Authentication

When patient data is being collected, those data that is collected with devices that are not registered in the device database will not be considered valid. Thus, device authentication is implemented in this way.

### A Device Entry in the Device Database

Each device entry in the database has the following fields AKA column names of the device database:
1. `name` - a `string` value which corresponds to the name of the device which can be easy for users to use to navigate the database as opposed to the unique device_id of every device entry in the device database
2. `firmware_version` - a `float` value which corresponds to the firmware version of the device.
3. `date_of_purchase` - a `string` value which corresponds to the date the device was purchased. The field value should be in ISO 8601 format.
4. `serial_number` - an `int` value which corresponds to the serial number of the device.
5. `mac_address` - a `string` value which corresponds to the MAC address of the device.
6. `machineID` - an `int` value which corresponds to the type of device the device is. (1. Thermometer, 2. BP Monitor, 3. Oximeter, 4. Weighing Scale, 5. Glucometer, 6. Height scale)

## Reporting Data

Data can be recorded by devices registered with the system. This data can then be entered into a "measurements database". 