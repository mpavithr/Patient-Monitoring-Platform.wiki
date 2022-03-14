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
        "attachment_video_url": "url"
        "attachment_audio_url": "url",
        "attachment_image_url": "url",
        "attachment_file_url": "url"

    }

To log messages to a chat, use the chat_module_RESTAPI.py to post a message onto the chat database. 

To retrieve messages from the database, that can be done through any of the identifying information as shown in the json above.

The database I selected for the chat module is SQLAlchemy - a type of relational database.

## API Definitions for Chat Module

## API User Stories for Chat Module
