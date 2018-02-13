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



### Freeboard

### Telegram Bot

## How they work together
## How to run it