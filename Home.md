# INTROSDE-UI

A minimalistic but complete Javafx user interface, consist into:
* a login page (StartingPageController.java), the classic login page with username and password.
* a sign up page (RegisterController.java), used to create a new user.
* a Doctor page (HomePageController.java), used to add and see measures.
* a Coach page (HomePageController.java), used to add and see activity
* a Dietologist page (HomePageController.java), used to ask for food just for name or for calories bound
* a Psycologist page (HomePageController.java), used to chose which goal follow and see the history of goal achieved or to do.
* an Account page (HomePageController.java), used just to logout.


# USAGE (Mac)

Download it and type into terminal:
* **/Library/Java/JavaVirtualMachines/jdk1.8.0_65.jdk/Contents/Home/bin/javafxpackager -makeall -appclass application.Main -name "UserInterface" -width 800 -height 600**

The dist folder will be created, in order to launch application double click on dist.jar or digit into terminal 

* **java -jar dist.jar**