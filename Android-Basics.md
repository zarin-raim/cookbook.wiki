# Activity and Layout

An **Activity** is a core android class which is responsible for drawing and app user interface and receiving input events.

On an app launch, it launches an Activity specified in Android Manifest with the correct `inten-filter` tag.

Activities have a associated layout file. **Layout** files are XML files that express what the app actually looks like by defining things, **Views**, like text, images and buttons, and where these Views will appear on screen.

The Activity of the Layout are connected by a process known as **Layout Inflation**. This process is triggered when the Activity starts. During LI, the Views defined in the XML layout files are turned (inflated) into Kotlin View objects in memory. Once this happens, the Activity can then draw these objects to the screen and also dynamically modify them.