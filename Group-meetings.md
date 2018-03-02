## Group meetings:

### Group meeting #1:

_participants: Johanna, Alexandru, and Alexandre_

1. Organizational aspects and methodologies

It has been decided that we will keep using GitHub and Git as version control to implement our platform. It has already been set up and is now ready to be used with the GitFlow WorkFlow. We will use GitHub as a tool to implement some of the Agile Methodologies for our project (scrum master, standup meeting, sprints, peer programming, Kanban board, etc). For those not very familiar with Git or the GitFlow WorkFlow, please see the section under the Introduction page on the Wiki.

2. Realistic planning

According to the Agile methodologies, we will implement our project over successive iterations called "sprints". The goal is to be finished by 27/02/18. Here is the breakdown of the 4 sprints we have agreed upon:

* Sprint 1: implementation of the beta version, over three days, starting on the **13/02/18 morning** and ending on the **15/02/18 evening**. The goal is to have a first working version of our platform. It must include all of the features desired in a basic but functional form. It is the responsibility of each **team** to deliver on time.
* Sprint 2: implementing the final version, over three days, starting on the **16/02/18 morning** and ending on the **20/02/18 evening**. The goal here is to iterate on our beta version to get our final version with everything working providing a more complex version of our platform.
* Sprint 3: shooting the videos _(promo and demo)_, over three days, starting on the **21/02/18 afternoon** and ending on the **23/02/18 evening**.
* Sprint 4: wrapping things up and preparing the oral discussion with the professors, over two days, starting on the **26/02/18 morning** and ending on the **27/02/18 evening**.

Finally, we will submit our work to the professors on the **27/02/18** to be able to have our oral discussion on the **02/03/18**.

3. Repartition of the work

A natural repartition of the work is to follow the different actors/components we have identified in the proposal. It has been decided that we would split the work into 4 distinct tasks:

* Message broker + Raspberry PI connector + Catalogs: :green_apple: **Alexandru** :green_apple:
* Freeboard: :green_apple: **Johanna** :green_apple:
* Thingspeak + Thingspeak adaptor: :pizza: **Luca** :pizza:
* Python postprocess engine + Telegram: :pizza: **Alexandre & Louise** :pizza:

Teams:
* :green_apple:: the members of this team will collaborate and help each other out, do some peer programming sessions
* :pizza:: same as for the other team

4. Rules

Let's each write what we are ready to commit to the team:
* :pizza: **Luca** :pizza:: stand-up meeting each day during this week.
* :pizza: **Alexandre** :pizza:: I commit to working 8h a day on the IoT project this upcoming week, 8h a day on Monday, Tuesday, Thursday of the next week, 4h on Wednesday and 6h on Friday, and 8h a day on Monday and Tuesday of the last week. Wednesday, 21st Feb., I have an exam at 2 pm and want to be able to revise for it on the morning. Friday, 23rd Feb., I am flying to London and flying back on Monday, 26th Feb., in the morning. You can count on me to help you out with your tasks as well as to give some Git tutos if you feel like that would be helpful for you, so don't hesitate to reach out! :muscle:
* :pizza: **Louise** :pizza:: This week I will not be able to work so much on the project since I have a lot of work here, but I have holidays next week so I will be able to work more starting from saturday! 
* :green_apple: **Alexandru** :green_apple::
* :green_apple: **Johanna** :green_apple:: I commit to work 4-6h a day this week until Friday and the week after until Wednesday. After that I will have to update my commitment depending on my other project. I will be gone the from Friday, 16th, at 5 pm until Sunday night. 

### Group meeting #2:

_participants: Johanna, Alexandru, and Alexandre_

1. Review of the last week and progress assessment

* :pizza: **Telegram** :pizza::
  * implementation tested manually and seem fully operational, waiting to be tested under real conditions.
  * implementation was delayed for different reasons _(mainly resolving issues on Freeboard and ThingSpeak)_, the implementation of the actual mechanism to send notifications to the Telegram bot and the implementation of the bot will be part of the next sprint.
  * this delay pushed Alexandre to finish the sprint on Friday morning instead of Thursday night.

* :green_apple: **Freeboard** :green_apple::

We searched how to display the graph from Thingspeak, but I don't think it's possible because Freeboard is made to retrieve the data and process it himself, so the only thing I could do is take the JSON of the data sent on Thingspeak and plot the graph on Freeboard. We talked about it and maybe we should drop out Thingspeak and send the data directly to Freeboard. We found a plugin to plot nice graphs, we tried it and it worked well. Louise also made a CherryPy server and she managed to get the page on her phone, which was on the same Wi-Fi and using the local ip address of her computer. The server is not finished because it doesn't display well, She thinks the problem comes from the static routes to get the css file but she didn't manage to make it work properly.

* :pizza: **Thingspeak** :pizza::

No news on that!

* :green_apple: **Message broker + Raspberry PI connector + Catalogs** :green_apple::

Work in progress!

* 💪 **Commitment** ✨: everybody is now committed to the project and ready to take ownership of their work! We now see eye to eye on this project and basic rules were reminded.

2. Plan for the upcoming week

The plan for this week is:
* implementation:
  * we decided to drop ThingSpeak: it seems to complicate our task and not adapted to our needs. Instead, a second Python PostProcess Engine will be implemented, it will act both as a subscriber and as a publisher. It will subscribe to the broker to topics about the different sensors _(temperature, humidity, umbrella status)_, process this data to have average values for the first two sensors and count the number of open umbrellas. It will be better suited to Freeboard, both in terms of communication and information processing. Implementation should be divided between Louise and Johanna.
  * Telegram: the implementation should be completed
  * Raspberry PI + Catalogs: the implementation should be completed
* proposal: it needs to be updated with regard to what has been said this morning
* videos: should be filmed during the week, Johanna offered to think about the videos and to organize the shooting of the videos
* presentation: email should be sent to Pr. Patti to ask for the presentation, send him our updated proposal, ask about the accessibility of our web server _(if by anyone on the network or not, in that case, we will have to think about how to do it with CherryPy)_

3. Today's tasks

* Agree on new data format and on the MQTT topics
* Continue implementation of our parts
* Send email to Pr. Patti

### Group meeting #3: - 27.07
_participants: Johanna, Alexandru, Luca, and Alexandre_

This is our last sprint. After finishing the tasks that are listed below, we should not modify anything related to the project. After the discussion with Pr. Patti, we agreed for presenting our project on **08.03.2018** at **11:00**.

The plan is to finish everything until 7-8 PM on 04.03.2018(Sunday) and to send the link with source code for verification and the videos. 


## Tasks:

### 1. Adapt actors for received requirements
### 2. Check _looping_ in getNextActorRequirements
### 3. Verify os.path and agree on a final folder structure
### 4. Freeboard running on cherrypy and testing with ThingSpeak
### 5. Implement RPI conn. in PC and RPI versions
### 6. Demo video
### 7. Presentation
    The presentation should be done in a way that we are presenting to sombedy that does not know anything about our project. So, we have to inlude in the presentation everything, the motivations of the idea, the architecture of the platform, the implementation, and of course, the obtained results. 
Also durng the presentation we should speak about the problems we encountered during the project implementation and the way we solved them
### 8. Update wiki for each actor in working working version
### 9. Format the source code for final commit


