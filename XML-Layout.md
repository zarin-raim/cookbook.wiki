## Activity and Layout

An **Activity** is a core android class which is responsible for drawing and app user interface and receiving input events.

On an app launch, it launches an Activity specified in Android Manifest with the correct `inten-filter` tag.

Activities have a associated layout file. **Layout** files are XML files that express what the app actually looks like by defining things, **Views**, like text, images and buttons, and where these Views will appear on screen.

The Activity of the Layout are connected by a process known as **Layout Inflation**. This process is triggered when the Activity starts. During LI, the Views defined in the XML layout files are turned (inflated) into Kotlin View objects in memory. Once this happens, the Activity can then draw these objects to the screen and also dynamically modify them.

##  View groups

View groups are responsible for holding multiple views on screen and helping to specify their positions.

### LinearLayout
It positions the views one after another horizontally as in a row of views (default) or vertically as in a stack of views.

```xml
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:orientation="vertical"
    android:layout_gravity="center_vertical"
    tools:context=".MainActivity">

    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="1"
        android:layout_gravity="center_horizontal"
        android:textSize="30sp"/>

    <Button
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_gravity="center_horizontal"
        android:text="Roll"/>

</LinearLayout>
```
* `match_parent` means that width/height will be same as the parent. In this case the parent is root, which is the size of the entire screen.
* `wrap_content` makes width/height match the height of its content 
* `30sp` scale independent pixels is a measurement for sizing text independently of the device's display quality
* Good practice: move all of the user facing strings inside of a resource file `strings.xml`. This allows us to define strings in one location and easily change them in the future anywhere they're used. Also it is easier to translate app to different languages and dialects.

### ConstraintLayout


## Connect views to the activity

During Layout Inflation, the Views defined in the XML layout files are turned (inflated) into Kotlin View objects in memory. Once this happens, the Activity can then draw these objects to the screen and also dynamically modify them.

Inflated View objects are organized into what's known as a view hierarchy tree, which is a tree of views that matches the structure in layout XML file.

To uniquely identify the specific object add ID in XML Layout for that object. Every time we define and ID for a view of the XML file, an integer constant is automatically created with that ID's name in a generated class called R (Resource).

To get the view object from your activity there is a method called `findViewByID(R.id.roll_button)`.
> Method #1. `findViewByID(R.id.roll_button)`

The activity will take the view hierarchy associated with it, search that hierarchy for the view with the ID you specified. Once it finds the view, it will return a reference to the Kotlin view object that we can use from our activity. To make this process efficient, we can make a field for the view. We can't initialize it until setContentView is called, so we use `lateinit` keyword. `lateinit` promises the compiler that the variable will be initialized before calling any operations on it.