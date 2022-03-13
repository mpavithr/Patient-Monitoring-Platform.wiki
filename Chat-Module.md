# Chat Module

The chat module allows users to send messages to one or more users. 
Messages are stored as strings in the database. Each chat log is unique and contains all identifying information needed to store and retrieve a chat log. It includes the user who is sending the message and the user recieving the message. 

.. code-block:: JSON

    {
        "_id": "<message_id>",
        "timestamp": "<timestamp the message was sent, UTC>",
        "sender_id": "<user who sent the message>",
        "reciever_id": "<user who will recieve the message>",
        "text": "<content of the message>",
        "attachments": [
            {
                "type": "video",
                "url": ""
            },
            {
                "type": "audio",
                "url": ""
            },
            {
                "type": "image",
                "url": ""
            },
            {
                "type": "file",
                "url": ""
            }
        ]
    }

To log messages to a chat, use the chat_module_RESTAPI.py to post a message onto the chat database. 

To retrieve messages from the database, that can be done through any of the identifying information as shown in the json above.

## Devices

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

## Code in the `src/device` folder

Highly recommended to read this section to understand how the device module code in this repository works!

How to run this file?

`python3 device_module_RESTAPI.py`

This launches a web service.

While this file is running, you may run any of the web applications present in /web_apps_REST_API folder to test out this RESTFUL system.

### device_module_RESTAPI.py

FLASK is used as the WEB service platform. This code file integrates the device module to become a RESTFUL system.

When it comes to devices, 

`GET` - this method allows the user to retrieve any device in the device database through the unique device ID of every device. If a device is not registered in the system, the method will let the user know that there is no such device ID (this edge case is handled in a sample web application). 

`POST` - this method allows the administrator to enter a new device into the device database granted the device ID is not already present in the device database. If such a scenario arises, that edge case is handled in a sample web application

`DELETE` - this method allows the administrator to delete a device from the system if he or she wishes, granted the device is present in the system. The edge case of deleting an absent device is handled in a sample web application.

`PUT` - this method allows the administrator to update a device's device entry fields. Granted that the device the administrator wants to update is already present in the system. That particular edge case is also handled in a sample web application.

When it comes to measurements, 

`GET` - this method allows the patient/medical professional to retrieve their/any measurement data in the measurement database through the unique measurement ID of every entry. If no such measurement exists, the method will let the user know that there is no such measurement (this edge case is handled in a sample web application). 

`POST` - this method allows the patient/medical professional to enter a new measurement into the measurement database granted the measurement was not already entered. If such a scenario arises, that edge case is handled in a sample web application

`DELETE` - this method allows the patient/medical professional to delete their/any measurement from the system if he or she wishes, granted the measurement is present in the system. The edge case of deleting a measurement not present is handled in a sample web application.

`PUT` - this method allows the patient/medical professional to update their/any measurement. Granted that the measurement is already present in the system. That particular edge case is also handled in a sample web application.

### web_apps_REST_API

This folder contains many sample web applications to test the RESTFUL system. You may run any of the code files by first running `device_module_RESTAPI.py` and then running a file present in this folder. 

The way the sample web applications work is that it may ask you (the person running the code) to enter a device json file or a measurement json file. The device json file should contain info about every device that the administrator wishes to register in the system. The measurement json file should contain info about measurements of patients. Look at `devices.json` and `measurements.json` for an idea of valid device and measurements json files. 

The web applications will then use POST to enter the devices and measurements into the device database and measurement database.

Then the web apps test the `GET`, `POST`, `PUT`, `DELETE` methods.

### device_module_unit_tests.py

When entering a new entry to the device database or the measurement database, a json file is asked as input. To test whether the input is a json file, whether the files are valid and so on and so forth, device_module_unit_tests.py was created to make sure that every entry that is going to be posted to the device database and the measurement database is valid. `pytest` is used to test all this. The files in `\data` are example test files.

