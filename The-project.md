## Main components

### Message Broker
1. _test.mosquitto.org_
* **Testing the broker for _Telegram pp.engine_.**

    `mosquitto_sub -h test.mosquitto.org -p 1883 -t /Turin/504734470/notifications`
    when the button is **not pressed** you will receive the following JSON:
    ```json 
    {
	"status": "closed",
	"location": {
		"latitude": 45.079298,
		"longitude": 7.65357
	},
	"chat_ID": 504734470
    }
    ```

    when the button is **pressed** you will receive the following JSON:
    ```json 
    {
	"status": "open",
	"location": {
		"latitude": 45.079298,
		"longitude": 7.65357
	},
	"chat_ID": 504734470
    }
    ```

* **Testing the broker for _ThingSpeak pp.engine_.**

    `mosquitto_sub -h test.mosquitto.org -p 1883 -t /Turin/+/sensors/#`

    when the button is **pressed** you will receive the following JSON messages:
    ```json 
    {
	    {
            "temperature": {
                            "value": 20
	                    "unit": "C"
                           },
            "humidity": {
                            "value": 40
	                    "unit": "%"
                           }
           }
    }

    {
	    "type": "temperature",
	    "value": 20,
	    "unit": "C"
    }
    ```

    ```json 
    {
	    "type": "humidity",
	    "value": 10,
	    "unit": "%"
    }
    ```

2. _iot.eclipse.org_

### Umbrella Catalog
The **catalog** stores information about all the actors. It receives messages from the actors and based on these messages it manages to register or to update a device/service.
* update 24/02
   - The URL at which a device/service can register or update its own information is: http://0.0.0.0:8080/iamalive
   - The device/resource has to make a **POST** request with the following response:

    ```json 
    {
	"type": "device",
	"deviceID": "RPI_1",
	"URL": "myURL",
	"sensors": [{
			"type": "temperature",
			"unit": "C",
			"value": 25
		},
		{
			"type": "humidity",
			"unit": "%",
			"value": 40
		},
		{
			"type": "button",
			"unit": "open/closed",
			"value": "open"
		}
	]
    }
    ```
   - **REGISTRATION** - After the registration, a new field("last_update") will be added by the catalog to the received JSON, and it will store the data in the catalog file and it will answer to the request with a message in the following format: 

    ```json
    Registered device with these data: {
    "URL": "myURL", 
    "sensors": [
        {
            "type": "temperature", 
            "value": 25, 
            "unit": "C"
        }, 
        {
            "type": "humidity", 
            "value": 40, 
            "unit": "%"
        }, 
        {
            "type": "button", 
            "value": "open", 
            "unit": "open/closed"
        }
    ], 
    "type": "device", 
    "deviceID": "RPI_1", 
    "last_update": "2018-02-24 17:54:42"
    } 
    ```
 

   - **UPDATE** - When a device/resource wants to update its information, it will send the JSON in the same format and it will receive the following answer: 

    ```json
    Updated device with these data: {
    "URL": "myURL", 
    "sensors": [
        {
            "type": "temperature", 
            "value": 25, 
            "unit": "C"
        }, 
        {
            "type": "humidity", 
            "value": 40, 
            "unit": "%"
        }, 
        {
            "type": "button", 
            "value": "open", 
            "unit": "open/closed"
        }
    ], 
    "type": "device", 
    "deviceID": "RPI_1", 
    "last_update": "2018-02-24 18:05:03"
    } 
    ```

  As you can notice, the "last_update" has been created at the registration, and changed after the update.


### Raspberry PI connector

### Fboard postprocess engine

### Tgram postprocess engine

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
* **launch_tgram_pp**: MQTT Subscriber, subscribes to the broker to get information about the umbrellas
* **CityManager**: main class, it is the one holding the MQTT client and which gets notified when the client receives the _on_message()_ callbacks. It commands the city to update the position of its users and in return knows when to send notifications to the Telegram bot.
* **User**: represents a user, a user is defined by his chat_ID _(from Telegram)_ and his location _(also provided by Telegram)_. It also has the status of its umbrella, open or closed.
* **Settlement**: superclass representing a settlement _(geographical area)_ of human beings, defined by two points: one in the left-upper hand corner of the map of the city, one in the right-bottom hand corner of the map of the settlement. Provides a way to check whether a pair of coordinates belongs to it through its method _isWithin()_.
* **City**: represents a city, inherits from **Settlement**. Based on the coordinates of its two defining points it creates a grid composed of N*N **Neighborhoods** _(N being chosen arbitrarily depending on the degree of granularity wanted)_. A **City** has a mapping between its users **Users** and its **Neighborhoods**. **City** provides a way to **CityManager** to update the position of the users and at the same time to retrieve the list of users to notify at each update.
* **Neighborhood**: represents a neighborhood of the city within the grid, maintains two sets, the set of the users present in the neighborhood with their umbrella closed and one with the ones with their umbrella opened. This is how it is able to detect when the number of open umbrellas go beyond a certain threshold and therefore when to notify the **CityManager**.
* **NotWithinAreaException**: aims to be raised in case the location of the user is not within the city that is managed, for the moment when raised it is caught and just logged, but it can be changed in the future.

Main script:
* launch_tgram_pp.py: instantiates a **CityManager**, starts it and subscribes to the notifications topic and then runs indefinitely.

Emulation of the users and testing:
* **MyPublisher**: implements a simple MQTT publisher.
* **TestPublisher1**: a simple test that aims at verifying the connection to the broker of our subscriber is operational and that it receives the messages correctly.
* **TestPublisher2**: a slightly more advanced test that lets you choose between 6 different scenarios total involving 3 different users. It is designed to play with the update of the position of the users and see if it knows when to send notifications.

5. Topic names

I suggest topics along these lines:
* /city/umbrellaID/notifications: for the rain warnings, in the messages will be needed the following information grouped together, user *chat_ID*, its location and the state of the umbrella
* city/umbrellaID/(location | temperature | humidity | status): temperature around the umbrella, humidity around the umbrella, its state, open or closed

6. JSON format

Format suggestion:
* for the messages under /city/umbrellaID/notifications/: {"chat_ID": _ID_, "location": {"latitude": _lat_, "longitude": _long_}, "status": "_s_", "timestamp": "_ts_"}
* for the messages under /city/umbrellaID/sensors/
  * under location/: {"latitude": _lat_, "longitude": _long_, "timestamp": "_ts_"}
  * under temperature/: {"value": _v_, "unit": "_u_", "timestamp": "_ts_"}
  * under humidity/: {"value": _v_, "unit": "_u_", "timestamp": "_ts_"}
  * under status/: {"value": "_v_", "timestamp": "_ts_"} 

7. Communication with Telegram

Using REST over HTTPS to make requests to the Telegram Bot, principally using **GET** and **POST**. This could allow us to notify the bot so that it can then send a notification to the corresponding user. This [link](https://core.telegram.org/bots/api#making-requests) points to the part of the API of Telegram that deals with it.

The payload has to be a JSON and it could be something like this: {"action": "notify", "user_ID": "chat_ID"}, since the **chat_ID** identifies the user in Telegram.

### ThingSpeak 
* Update 23/02 - ThingSpeak can be used both as a dashboard and as a post-process engine, since it provide a way of diplaying data and tools to process data.
1. Use **MQTT** to send data to a channel [more info here](https://it.mathworks.com/help/thingspeak/publishtoachannelfeed.html)
2. Use ThingSpeak API to provide a way to access processed data through **REST** [info here](https://it.mathworks.com/help/thingspeak/rest-api.html). In our case, we use the API to make GET requests from _freeboard_ and to display data there.


### Freeboard

1. How does it work?

Freeboard consists of two main parts: the datasources and the widgets. The datasources determine where we pull our data from, how often the data is updated and how the data is distributed. The widgets implement the way of depicting the data and specify how to handle the given data format. The widgets and datasources are defined in plugins.

2. What do we have to do? _(Probably)_

* We will have to program a plugin for a new datasource, that gets information from ThingSpeak. In addition to that, there might be the necessity for a widget plugin to depict the received data in the correct way.
* We will need to find a way on how to make our Freeboard available on our server and how to update it.

3.  Update 23/02

* Use chrome to build the dashboard, otherwise it will not be possible to save&download **.json** configuration!

* Adding a JSON datasource using ThingSpeak API 
  1. After registering on ThingSpeak and after setting up a channel, you will be able to access your channel via a specific API - ex: _https://api.thingspeak.com/channels/433595/feeds.json?api_key=O2YLCC8UG2MW2HGT&results=2_
  
  2. Configure Datasource as in the [link](https://c.radikal.ru/c00/1802/eb/7e71cf253799.png)

  3. Configure Widget as Text [example](https://b.radikal.ru/b31/1802/1e/f544b03ba442.png)

  4. Configure Widget as HTML [example](https://d.radikal.ru/d21/1802/f7/eb529b6e5a61.png)
     In the HTML field you can integrate the frames of the plots provided by the ThingSpeak

  5. Configure widget as Gauge [example](https://radikal.ru/lfp/c.radikal.ru/c12/1802/93/fdd64336b032.png/htm)

  6. Final Configuration: [example](https://d.radikal.ru/d28/1802/a0/6b23f301861e.png). After configuration click **SAVE FREEBOARD** button.

      



### RainBot :rainbow::umbrella:: our Telegram bot

1. Naming and creation

Our bot has been created with the help of the **BotFather**. Its name is _RainBot_ and its username, with which you can find it on Telegram, is _TheRainBot_.

2. The implementation of **RainBot**

Requirements:
* telegram
* python-telegram-bot
* emoji

The implementation of our Telegram bot microservice follows an OOP approach and it is split amongst the following classes and scripts:
* **launch_bot.py**: to start the bot
* **BotManager**: has a subscriber to the messages published by the dedicated postprocess engine and an instance of our bot
* **RainBot**: it is our bot, it is the point of contact and interaction with our users
* **User**: to represent a user
* **Umbrella**: to represent the umbrella of a user, this class is in charge to communicate to the raspberry PI to pair the chat_ID to the umbrella and then to send/update the location of our user

## How they work together

## How to run it

* #**PC version**
1. Clone the repository

   `git clone https://github.com/afproy/IoTProject.git`

2. run the catalog
   in the folder **/IoTProject/src/catalog** write the following command in terminal:

   `python2 catv1.py`

3. run ThingSpeak adaptor
   in the folder **/IoTProject/src/postprocess/ts_pp** write the following command in terminal:

   `python2 thingspeak_adaptor.py`

4. run Telegram post-process engine
   in the folder **/IoTProject/src/postprocess/tgram_pp** write the following command in terminal:

   `python3 launch_tgram_pp.py`

5. run the Telegram bot
   in the folder **/IoTProject/src/interface/telegram_bot** write the following command in terminal:

    `python3 launch_bot.py `

6. run the CherryPy server for the Freeboard dashboard
   in the folder **/IoTProject/src/freeboard** write the following command in terminal:

   `python2 fb_server.py`

   remember the host and the port on which the server has started, this will be needed later. You can find it just after it starts to operate by searching in the terminal for this message: 
   
   `ENGINE Serving on http://0.0.0.0:8088`

7. run the Raspberry Pi connector
in the folder **/IoTProject/src/rpi_connector/** write the following command in the terminal:

   `python rpi_connector.py`

--------------------------------------------------------------------------------------

Now all the actors are registered to the catalog and are ready to operate.

At this moment, you have to search in _telegram_: **@TheRainBot**

1. Start the bot by writing the following command in the chat

   `/start`

2. Provide the ID of the Umbrella _(in our case is RPI_1)_ by writing this in the chat:

   `RPI_1`

3. Share your location _(You should be in Turin)_ by tapping on the button **send my location**.

4. Emulate some open umbrellas in the city.
   In the folder **/IoTProject/src/postprocess/tgram_pp/tests** write the following command in the terminal:

   `python3 demo_script.py`

   By running this script, 16 users with their umbrella open will be placed in the city. One user per neighborhood _(artificially created to represent city and map users)_, and the prompt will ask you what to do with the next 16. 

   The following message will be printed when you run it:
   _Welcome to the demo! Umbrellas 0 to 15 have been placed in each of the 16 neighborhoods composing the grid that represents Turin. You can now play with the following commands:_
   ```
   - '0' to close umbrellas 16 to 31,
   - '1' to open them,
   - 'end' to end the demo.
   ```
   
   By pressing '0', one more user will be placed in each neighborhood with the umbrella 'closed'
   By pressing '1', the status for the umbrella will change into 'open' for all the users and you should receive a notification from the RainBot on your Telegram conversation with the bot.


--------------------------------------------------------------------------------------

- Visualising the data on **Freeboad**:

1. open a browser and use the address that we mentioned in step 6 when we initialized the actors.
2. access the webpage at the following address:

   `http://0.0.0.0:8088/index.html`

3. click on LOAD FREEBOARD and select **Ths_final.json** from **/IoTProject/src/freeboard/freeboard/examples**

4. In order to visualize the data, we should open our umbrella otherwise the data is not relevant. So, on the terminal on which you are running rpi_connector.py, the prompt is waiting for the state of the button. 

If you write 0 in the prompt -> the umbrella is still closed and we are not sending any data about the sensors, we are sending only the status of the umbrella and the location to the Telegram post-process engine.

If you write 1 in the prompt -> the umbrella is open, and the status and location are published to the Telegram post-process engine and the temperature and humidity to the ThingSpeak adaptor. After a while, the data should be visible on the dashboard. 

--------------------------------------------------------------------------------------

- Visualizing data on ThingSpeak

   Access this [link](https://thingspeak.com/channels/426828) for visualizing data on the ThingSpeak platform. 

--------------------------------------------------------------------------------------

* #**Raspberry Pi Version**