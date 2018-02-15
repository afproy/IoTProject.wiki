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

### Conclusion:

## Sprint 2: Implementation of the final version

## Sprint 3: shooting the videos :movie_camera: 

## Sprint 4: preparing the oral discussion :confetti_ball: 