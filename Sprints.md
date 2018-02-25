## Sprint 1: Implementation of the BETA version

### Day #1:

1. :pizza: **Python PP Engine + Telegram**, edit by Alexandre :pizza::
* completed step 1 regarding the documentation and the definition of the scope of the microservice, updated the Wiki accordingly.
* completed step 2 regarding the API and the communication topics and formats, updated the Wiki accordingly.
* created a Telegram Bot with the **Botfather** called it _myechobot_bot_. Reused example code of a python "echo" bot, ran it on my computer, and tried to communicate with it on Telegram, it works quite smoothly and this is fun. I think playing with an example like this and enriching it with richer features will help us understand how the bots work and how we can make them do what we want.

2. :green_apple: **Freeboard**, edit by Johanna :green_apple::
* started research about how Freeboard works
* tried to implement MQTT as a Datasource, only worked in the Wifi at home

3. :pizza: **Thingspeak** :pizza::

4. :green_apple: **Message broker + Raspberry PI connector + Catalogs** :green_apple::

### Day #2:
1. :pizza: **Python PP Engine + Telegram**, edit by Alexandre :pizza::

* Postprocess:
  * implemented MQTT subscriber
  * started to implement hierarchy of classes for the postprocess engine to try out the MQTT subscriber
  * tested the implementation and it is working
  * modified topics and JSON format

* Freeboard:
  * Looked into Freeboard with Johanna, the tool is not very well documented and though it offers the possibility to add plugins both for the data sources and for the data representation it might be too complicated for the purposes of this project, up for debate. A possible development would be to develop two plugins based on the ones we were provided for lab 2:
    * one for the data source: that would poll the URL provided by ThingSpeak, therefore, providing the link as a possible data source
    * one for the data representation: that would implement a sort of "placeholder" for an <iframe ...> </iframe> to display the data source
  * This could be a possible idea and would depend on how comfy Johanna is with this idea. Otherwise I think a simpler solution would be to develop our own dashboard with just the placeholders we want but to make this responsive might imply to look into web technologies and potentially implement things that would be similar to the plugins for Freeboard.

2. :green_apple: **Freeboard**, edit by Johanna :green_apple::
* researched how to feed data from Thingspeak into Freeboard
* researched how to exploit Restful cherrypy for Freeboard. During this Alexandre and I discovered that the '0.0.0.0' Port does not seem to actually deploy our server publicly. That means we cannot access the address and it's features from a different computer
* Alexandre looked into Dweet.io as a datasource. It is a kind of a Broker. Next step will be to try, if we can feed Thingspeak graphs through Dweet. Otherwise we will have to look for different possibilities including possibly eliminating Freeboard from our project structure.

3. :pizza: **Thingspeak** :pizza::

4. :green_apple: **Message broker + Raspberry PI connector + Catalogs** :green_apple::

### Day #3:

1. :pizza: **Python PP Engine + Telegram**, edit by Alexandre :pizza::

* implemented step 4 of the Python postprocess engine:
  * acting on _on_message()_ callbacks: by calling **CityManager**'s method _notify()_ which in turns call the _updateUser()_ method on its attribute **City**, this has for effect to update, if necessary the position of the user on the map and to check whether notifications need to be sent.
  * turning Turin's map into a grid of *Neighborhoods*: when an instance of **CityManager** is created it instantiates its attribute **City** which is the city that it manages. This instantiation has for effect to create from two points a grid of n*n **Neighborhoods**. The position of the users will be mapped on these arbitrary neighborhoods to be able to send them notifications when necessary.
  * updating the user's location: **City**'s method _updateUser()_ updates the position of the users within the grid.
  * determining when to send notifications: while updating the position of the users, the **Neighborhoods** monitor themselves and are able to determine when to send a notification to the users whose umbrella is closed when the number of open umbrellas exceeds a certain threshold.
  * sending notifications: a list of users to warn is returned to the **CityManager** which then can send notifications to the Telegram bot, for now, and as the Telegram bot is not implemented yet it just prints on the terminal that a notification is being sent.

2. :green_apple: **Freeboard**, edit by Johanna :green_apple::
* started implementing a datasource plugin that makes it possible to get html from the thingspeak link. I did not completely succeed, since the datasource was shown but didn't update the given link.

3. :pizza: **Thingspeak** :pizza::

4. :green_apple: **Message broker + Raspberry PI connector + Catalogs** :green_apple::

### Conclusion:

1. :pizza: **Python PP Engine + Telegram**, edit by Alexandre :pizza::
  * implementation tested manually and seem fully operational, waiting to be tested under real conditions.
  * implementation was delayed for different reasons _(mainly resolving issues on Freeboard and ThingSpeak)_, the implementation of the actual mechanism to send notifications to the Telegram bot and the implementation of the bot will be part of the next sprint.
  * this delay pushed me to finish the sprint on Friday morning instead of Thursday night.

2. :green_apple: **Freeboard**, edit by Johanna :green_apple::
* implementation of the datasource plugin works now. The datasource does get the html of the thingspeak link. However, the widget does not display it as a graph. For sprint 2 I suggest that Louise looks into the reason why it does not display the right thing and if maybe a special widget plugin is needed as well. Additionally, I will have to figure out how we can make our freeboard available on our server and how we can save updates _(or are they not necessary?)_.
* I will be gone for the weekend and resume my work on Monday.

3. :pizza: **Thingspeak** :pizza::

4. :green_apple: **Message broker + Raspberry PI connector + Catalogs** :green_apple::

## Sprint 2: Implementation of the final version

### Day #1:

1. :pizza: **Telegram**, edit by Alexandre :pizza::

2. :green_apple: **Freeboard**, edit by Louise :green_apple:: I searched how to display the graph from Thingspeak, but I don't think it's possible because Freeboard is made to retrieve the data and process it himself, so the only thing I could do is take the JSON of the data sent on Thingspeak and plot the graph on Freeboard. I talked about it with Alexandre and maybe we should drop out Thingspeak and send the data directly to Freeboard. Alexandre found a plugin to plot nice graphs, I tried it and it worked well. I also made a CherryPy server and I managed to get the page on my phone, which was on the same Wi-Fi and using the local ip address of my computer. The server is not finished because it doesn't display well, I think the problem comes from the static routes to get the css file but I didn't manage to make it work properly.

3. :pizza: **Thingspeak** :pizza::

4. :green_apple: **Message broker + Raspberry PI connector + Catalogs** :green_apple::

### Day #2:

1. :pizza: **Telegram**, edit by Alexandre :pizza::

2. :green_apple: **Freeboard**, edit by Louise :green_apple:: I fixed the problem with the css, now everything is loading perfectly. I looked how to save the dashboard configuration, I had 2 major issues: 
-  The "save freeboard" button is not working, it is supposed to make a Post request, but this doesn't work. I looked online and some people said they have issues with Firefox and that it only worked with Google Chrome, so maybe the problem come from this, but I work on Ubuntu and I couldn't download Chrome to check.
- Then, I tried to load an already existing dashboard. This didn't went as expected because the datasource and the panel were created, but I still had to enter which kind of data and widget I wanted to use (but all the settings except that were already there). 

3. :pizza: **Thingspeak** :pizza::

4. :green_apple: **Message broker + Raspberry PI connector + Catalogs** :green_apple::

### Day #3:

1. :pizza: **Telegram**, edit by Alexandre :pizza::

2. :green_apple: **Freeboard**, edit Johanna :green_apple:: I developed a python post processing engine to feed data to Freeboard via MQTT. It includes an adapter that implements a publisher and subscriber at the same time. It is implemented to receive data from the umbrellas about humidity, temperature and the status of the umbrella. It publishes information about the number of open umbrellas constantly, as well as an average of temperature and humidity hourly and daily. The JSON format for temperature and humidity was established to make it readable for the Highcharts Plugin of Freeboard, while the number of umbrellas was supposed to be depicted in a gauge. While testing a bug was identified. Seemingly the Subscriber never receives information about temperature etc. and thus is not able to make any calculations.

3. :pizza: **Thingspeak** :pizza::

4. :green_apple: **Message broker + Raspberry PI connector + Catalogs** :green_apple::

### Conclusion:

1. :pizza: **Telegram**, edit by Alexandre :pizza::

2. :green_apple: **Freeboard**, edit by Johanna :green_apple:: 
**Fboard post processing engine**:
-The MQTT Plugin for Freeboard does not work. After trying different Brokers, with and without websockets and even a local broker, it still is not working. Due to that and the bug in post processing engine, it will not be used after all.
3. :pizza: **Thingspeak** :pizza::

4. :green_apple: **Message broker + Raspberry PI connector + Catalogs** :green_apple::

## Sprint 3: shooting the videos :movie_camera: 

1. 🍏 **Promo video**, edit by Johanna 🍏:
- shooting the scenes on Friday 23rd with Alexandre
- cutting the movie on Sunday 25th

## Sprint 4: preparing the oral discussion :confetti_ball: 