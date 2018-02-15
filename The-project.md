## Main components

### Message Broker

### Umbrella Catalog

### Raspberry PI connector

### Thingspeak adaptor

### Thingspeak postprocess engine

### Python postprocess engine

1. Documentation

The Python post process engine will receive as input: ID, location and the status (open/closed) for each umbrella. The script itself will be implemented in a MQTT fashion and it will act as a subscriber to receive the data. It will then send notifications to the interested users based on the processed data.

Using the post process engine we can isolate the raw data that will be sent by umbrellas and the GUI on which notifications will appear (Telegram). So, the system is more flexible and new features (i.e. new interface for notifications) can be added without modifying the entire platform. This will be the actor in charge of sending rain warnings to the users.

2. Needs

It needs to know:
* the address of the broker it needs to subscribe to
* the topics it will subscribe to
* for every user: his/her telegram chat_ID, the umbrella ID _(to map user IDs to umbrella IDs, to be discussed)_, the location of the user _(provided by the telegram bot)_
* how to communicate with the telegram bot to notify it when to send a notification to the user, potentially like this:
![](https://core.telegram.org/file/811140979/3/5p52TWl9X2o/5c6d684ee0d6a4399d)

3. Scope of the microservice

The microservice should restrict itself to dividing the city into a grid, mapping the users on the grid at all times, and if in a cell of the grid there are more than a certain number of users with their umbrella open, notify the Telegram bot so that it can notify the users by sending them a message.

4. API

The microservice will be developed in an OOP approach, therefore it will exhibit the following classes:
* **PyPPEMQTT**: MQTT Subscriber, subscribes to the broker to get information about the umbrellas
* **User**: represents a user, a user is defined by his chat_ID _(from Telegram)_ and his location _(also provided by Telegram)_. It has an umbrella.
* **Umbrella**: represents the umbrella of a user, can be open or closed
* **City**: represents a city, is defined by two points: one in the left-upper hand corner of the map of the city, one in the right-bottom hand corner of the map of the city. Based on these coordinates it creates a grid composed of cells of size N*M _(N and M being determined by the size of the city, calculated once we have the first two coordinates)_. A **City** is composed of **Users**. **City** will provide a way to **PyPPEMQTT** to update the position of the users. **City** will then decide how to notify the Telegram bot _(to be defined)_

5. Topic names

I suggest topics along these lines:
* /city/notifications/umbrellaID: for the rain warnings, in the messages will be needed the following information grouped together, user *chat_ID*, its location and the state of the umbrella
* city/umbrellas/umbrellaID/(location | temperature | humidity | status): temperature around the umbrella, humidity around the umbrella, its state, open or closed

6. JSON format

Format suggestion:
* for the messages under /city/notifications/umbrellaID: {"chat_ID": _ID_, "location": {"latitude": _lat_, "longitude": _long_}, "status": "_s_", "timestamp": "_ts_"}
* for the messages under city/umbrellas/umbrellaID/
  * under location/: {"latitude": _lat_, "longitude": _long_, "timestamp": "_ts_"}
  * under temperature/: {"value": _v_, "unit": "_u_", "timestamp": "_ts_"}
  * under humidity/: {"value": _v_, "unit": "_u_", "timestamp": "_ts_"}
  * under status/: {"value": "_v_", "timestamp": "_ts_"} 

7. Communication with Telegram

Using REST over HTTPS to make requests to the Telegram Bot, principally using **GET** and **POST**. This could allow us to notify the bot so that it can then send a notification to the corresponding user. This [link](https://core.telegram.org/bots/api#making-requests) points to the part of the API of Telegram that deals with it.

The payload has to be a JSON and it could be something like this: {"action": "notify", "user_ID": "chat_ID"}, since the **chat_ID** identifies the user in Telegram.

### Freeboard

### Telegram Bot

## How they work together
## How to run it