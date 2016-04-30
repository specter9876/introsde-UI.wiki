# INTROSDE-UI


## DESCRIPTION
The virtual life coach system has the aim of help people (N users are allowed to registrate) who want to achieved a better healthy life status. This is perform by providing:
* registration of health measures and activities
* history of all measures and activities
* feedback on measure addition
* motivational quotes
* set of goals to achieve
* food suggestion for calories bound
This features well be useful for beginner and expert user who wants to monitoring their own progress.


## ARCHITECTURE

As we can see in the Fig. 1 the virtual life coach project is composed into 3 main block:
* User Interface
* System Logic
* Data sources

![](https://www.dropbox.com/s/119tbedj36lgg36/Schermata%202016-04-30%20alle%2015.19.22.png?dl=0)




## CODE

A minimalistic but complete Javafx user interface, consist into:
* a login page (StartingPageController.java), the classic login page with username and password.
* a sign up page (RegisterController.java), used to create a new user.
* a Doctor page (HomePageController.java), used to add and see measures.
* a Coach page (HomePageController.java), used to add and see activity
* a Dietologist page (HomePageController.java), used to ask for food just for name or for calories bound
* a Psycologist page (HomePageController.java), used to chose which goal follow and see the history of goal achieved or to do.
* an Account page (HomePageController.java), used just to logout.


## USAGE (Mac)

Download it and type into terminal:
* **/Library/Java/JavaVirtualMachines/jdk1.8.0_65.jdk/Contents/Home/bin/javafxpackager -makeall -appclass application.Main -name "UserInterface" -width 800 -height 600**

The dist folder will be created, in order to launch application double click on dist.jar or digit into terminal 

* **java -jar dist.jar**