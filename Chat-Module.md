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
        "attachment_video_url": "url, url"
        "attachment_audio_url": "url",
        "attachment_image_url": "url",
        "attachment_file_url": "url"

    }

To log messages to a chat, use the chat_module_RESTAPI.py to post a message onto the chat database. 

To retrieve messages from the database, that can be done through any of the identifying information as shown in the json above.

The database I selected for the chat module is SQLAlchemy - a type of relational database.

## API Definitions for Chat Module

FLASK is used as the WEB service platform. The code file chat_module_RESTAPI.py integrates the chat module to become a RESTFUL system. 

`GET` - this method allows the doctor or patient to retrieve any message log from the chat database through the unique chat ID of every message log. If a chat is not registered in the system, the method will let the user know that there is no such chat ID (this edge case is handled in a sample web application). 

`POST` - this method allows the administrator to enter a new message into the chat database granted the chat with the same chat ID is not already present in the chat database. If such a scenario arises, that edge case is handled in a sample web application

`DELETE` - this method allows the patient or the doctor to delete a chat from the system if he or she wishes, granted the chat is present in the system. The edge case of deleting an absent chat is handled in a sample web application.

`PUT` - this method allows the administrator to update a chat's chat-entry fields. Granted that the message the administrator wants to update is already present in the system. That particular edge case is also handled in a sample web application.


## API User Stories for Chat Module

The patient should be able to leave audio or video or image or text attachments in any message to the medical professional from the web or mobile application and vice versa.

The medical professional should be able to read the text message from patients as well as be able to have the url links to the voice and video and file and image messages and vice versa.

## Testing for Chat Module

Similar to the device module, pytest controls the unit testing.




