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

Constraint is a connection or alignment to another UI element, to the parent layout, or to an invisible guideline.
Advantages of ConstraintLayout
- make responsive to screens and resolutions
- usually flatter view hierarchy
- optimized for laying out its views
- free form - place vies anywhere, and the editor helps add constraints

## Connect views to the activity

During Layout Inflation, the Views defined in the XML layout files are turned (inflated) into Kotlin View objects in memory. Once this happens, the Activity can then draw these objects to the screen and also dynamically modify them.

Inflated View objects are organized into what's known as a view hierarchy tree, which is a tree of views that matches the structure in layout XML file.

To uniquely identify the specific object add ID in XML Layout for that object. Every time we define and ID for a view of the XML file, an integer constant is automatically created with that ID's name in a generated class called R (Resource).

To get the view object from your activity there is a method called `findViewByID(R.id.roll_button)`.
> Method #1. `findViewByID(R.id.roll_button)`

The activity will take the view hierarchy associated with it, search that hierarchy for the view with the ID you specified. Once it finds the view, it will return a reference to the Kotlin view object that we can use from our activity. To make this process efficient, we can make a field for the view. We can't initialize it until setContentView is called, so we use `lateinit` keyword. `lateinit` promises the compiler that the variable will be initialized before calling any operations on it.

### Binding
When we use findViewByID method, Android has to traverse the view hierarchy to find it for us at runtime, this can take enough time that it can slow down the app for the user. 

To fix this there is a technique and pattern called Data Binding, that allows us to connect a layout to an a activity or fragment at compile time. The compiler generates a helper class called a binding class when the activity is created. Then we can access the view through this generated binding class.

#### Views

1. Enable databing

build.gradle(Module: .app)
```gradle
android {
    buildFeatures {
        viewBinding true
    }
}
```

2. Create a variable to access views

...Activity.kt
```kotlin
class ...Activity.kt : ...Activity() {
    private lateinit var binding: Activity...Binding
    override fun onCreate(...) {
        binding = Activity...Binding.inflate(layoutInflater)
        setContentView(binding.root)
    } 
}
```

#### Data
Binding view to a data class, so that the data is directly available to the view.

1. Create class for data

MyName.kt
```kotlin
data class MyName(
    var name: String = "",
    var nickname: String = "")
```

2. Connect class to the layout

activity_....xml
```xml
<layout>
    <data>
        <variable
            name="myName"
            type="path.to.class.MyName" />
    </data>
</layout>
```

3. Reference to the data

```xml
<TextView
    android:text="@={myName.name}/>
```

4. Create actual data

...Activity.kt
```kotlin
class ...Activity.kt : ...Activity() {
    private lateinit var binding: Activity...Binding
    private var myName: MyName = MyName(name = "John Doe")

    override fun onCreate(...) {
        binding = Activity...Binding.inflate(layoutInflater)
        binding.myName = myName
        setContentView(binding.root)
    } 
}
```

## App Navigation

### Navigation patterns and controls
Action bar is a dedicated space for app branding and identity that also indicates the user's location in the app. It gives access to navigation features in a predictable way, such as navigation drawer, app button and overflow menu.

The overflow menu is a drop-down list of items that can contain navigation destinations.

The drawer icon is used to open the navigation drawer, which is a menu with a header that slides out from the side of the app.

Fragment is a portion of the UI of that activity. Activity can contain one or more fragments and we could swap them for other fragments.

### Fragments

The activity operates as a frame that contains the UI fragments and can provide UI elements that surround the fragment.

UI fragments generally operate like a view within the activity's layout, but like an activity you must create a subclass of fragment to use it.

This gives you a layout with a convenient place to put UI logic, the foundation of a reusable UI component. Activities now the OS's entry point to the app, since most of UI end up being implemented in the fragments, but the OS can only open activities.

Within an activity, we tell Android which layout to use by calling `setContentView` in `onCreate`.

The activity then inflates the layout and places it correctly within the activity's layout hierarchy.

With fragments we manually inflate and return the inflated layout within the `onCreateView` method which is independent of `onCreate`

Fragments do not inherit from the context class (activities do), we have to use context property within a fragment to have access to `AppData` typically associated with the context

### Navigation
As we navigate through activities in Android, the previous activities from within the app as well as from previous apps are arranged in the Back Stack. It is ordered based upon the order in which each activity is opened.

Fragments can have similar back stack, except that the entire stack is contained within the activity. All of this is controlled by a class called the fragment manager.

When a fragment is instantiated by the fragment manager, the fragment transaction can optionally be added to the fragment back stack.

### Android's Principles of Navigation

1. There's Always a Starting Place

Apps have a fixed starting destination, which is the screen the user sees, and they launch your app from the launcher. This destination should also be the last screen the user sees when they return to the launcher after pressing the back button.

2. You Can Always Go Back

The navigation state of your app should be represented with a LIFO structure - back stack. This navigation stack has start destination  at the bottom of the stack and the current destination at the top of the stack. Operations that change the navigation stack should always operate on the top of the navigation stack, either by pushing a new destination onto the top of the stack or poping the topmost destination off the stack.

3. Up goes Back (Mostly)

Involves the way the user gets back to a previous destination. The up button in the action bar and the system back button both work the same way when navigation within your apps task.

The back button will also navigate out of your app into other apps, typically the launcher. Correspondingly, if the user is at the start destination, the up button should not be shown.

### Back stack manipulation
A navigation action can manipulate the back stack as it moves to the next destination.

Pop inclusive tells the navigation component to pop FragmentTransactions over, until it finds the one that returns the selected fragment including the fragment transaction. Othrewise it executes.

### Intents and Sharing
An **intent** indicates intention of your app - description of something that the app wants an activity to perform.
- **explicit** intent is used to launch an activity using the name of the target activity class, typically used to launch other activities within your application.
- **implicit** intent provide an abstract description of the operation to be performed, to launch activities that are exposed by other applications. 

Intent Action is the type of thing that the app wants to have done on its behalf. 

Intent category adds a subtype to the action.

Intent data type allows activities to support specific data types.