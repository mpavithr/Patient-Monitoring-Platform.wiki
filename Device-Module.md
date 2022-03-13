# Device Module

## Registering Devices

Patient Data is recorded from devices that are registered with the system. Devices must be registered and each device when registered will be assigned a unique indentifier assigned to the system. Administrator users can use the REST API (device_module_RESTAPI.py) to register devices by using `device/POST` which will then enter a new device entry into the device database. Every new entry in the device database can be identified by a unique identifier called the device_id. 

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

## Patient Data

Data can be recorded by any user registered with the system. This data can then be entered into a "measurements database". Each entry in the measurement database is identified by a unique id called the `measurement_id`. The measurements database is linked to the device database through the device_id.

### A measurement entry in the measurement database

Each measurement entry in the database has the following fields AKA column names of the measurement database:
1. `device_id` - a `int` value which corresponds to the unique id of every device registered with the system. Is the same `device_id` that numbers every entry in the device database.
2. `patient_id` - a `int` value which corresponds to the unique id of every user registered with the system. Is the same `user_id` that numbers every entry in the user database. This field will only contain patient's user IDs.
3. `assigner_id` - a `int` value which corresponds to the unique id of every user registered with the system. Is the same `user_id` that numbers every entry in the user database. This field will only contain medical professional's user IDs.
4. `machineID` - an `int` value which corresponds to the type of device the device is. (1. Thermometer, 2. BP Monitor, 3. Oximeter, 4. Weighing Scale, 5. Glucometer, 6. Height scale)
5. `date_assigned` - a `string` value which corresponds to the date the instruction to take the measurement was assigned by a medical professional to a patient. The field value should be in ISO 8601 format.
6. `date_returned` - an `string` value which corresponds to the date the measurement taken of a patient was returned to the system. The field value should be in ISO 8601 format.