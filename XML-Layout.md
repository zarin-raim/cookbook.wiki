# View groups

View groups are responsible for holding multiple views on screen and helping to specify their positions.

## LinearLayout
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

## ConstraintLayout