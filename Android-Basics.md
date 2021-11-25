## Lifecycle

Lifecycle is made up of the different states that the activity goes through from when it's first initialized to when it's finally destroyed.

States are:
- Initialized - starting state, immediately goes to Created
- Created - created, but not visible and doesn't has focus
- Started - visible, doesn't have focus
- Resumed - running visible and has focus
- Destroyed - can be ejected from memory at any point and should not be referenced or interacted with

States are needed to program 
- proactively - to clean up unused resources
- defensively - in case OS restarts an app

### Activity lifecycle
Started - resumed - visible lifecycle

We often need to change behaviour or run some code, when activity's lifecycle state changes.

Activity Lifecycle Callbacks:
- onCreate
  - created, called once, but not yet visible
  - one time initializations
- onRestart - same as onCreate if app already created
- onStart
  - about to become visible
  - can be called many times (ex. when navigate to home screen)
  - start sensors, animations, etc. when visible
- onResume 
  - has focus (user can interact)
  - start sensors, animations, etc. when has focus
- onPause 
  - loses focus (mirrored onResume)
  - stop sensors, animation when doesn't have focus
  - keep fast, next activity can't appear until not finished
- onStop 
  - goes off screen (mirrored onStart)
  - stop everything that shouldnt run when not visible
  - save data
- onDestroy 
  - final tear down
  - release any resources that are related to the activity

> Application class is a base class that containts global application state for entire app.

### Fragment lifecycle

Callbacks

- onCreate 
  - similar to activity's
  - fragment is created
- onCreateView
  - called between onCreate and onActivityCreated
  - create view
- onStop
  - similar to activity's - when user leaves fragment
  - save fragment state (data)

other callbacks:
- onAttach: When the fragment is first attached to the activity. This is only called once during the lifecycle of the fragment.
- onActivityCreated: Called when the activity onCreate method has returned and the activity has been initialized. If the fragment is added to an activity that's already created, this still gets called. It's purpose is to contain any code the requires the activity exists and it is called multiple times during the lifecycle of the fragment. Here you should:
  - Execute any code that requires an activity instance
- onStart: Called right before the fragment is visible to the user.
- onResume: When the activity resumes the fragment. This means the fragment is visible, has focus and is running.
- onStop: Called when the Activity’s onStop is called. The fragment no longer has focus.
- onDestroyView: Unlike activities, fragment views are destroyed every time they go off screen. This is called after the view is no longer visible.
  - Do not refer to views in this callback, since they are destroyed
onDestroy: Called when the Activity’s onDestroy is called.
- onDetach: Called when the association between the fragment and the activity is destroyed.

### Cheatsheets
[Single activity](https://medium.com/androiddevelopers/the-android-lifecycle-cheat-sheet-part-i-single-activities-e49fd3d202ab)

[Multiple activities](https://medium.com/androiddevelopers/the-android-lifecycle-cheat-sheet-part-ii-multiple-activities-a411fd139f24)

[Fragments](https://medium.com/androiddevelopers/the-android-lifecycle-cheat-sheet-part-iii-fragments-afc87d4f37fd)

### Lifecycle library
LifecycleOwner is a class that has a lifecycle, ex. Activities and Fragments.
LifecycleObservers allow objects to observer LifecycleOwner.
> Observer Pattern: subject and observers. Observers are "watching" the subject. When the state of the subject changes, it notifies its list of all observers.

> Configuration change is a major change a device undergoes that causes the activity to be rebuilt


## Architecture

Application architecture is agreed upon set of design rules - basic bones and structure of your app.
 
Applicatiob architecture is a way of designing your app's classes and relationships between them.
- code base more organized
- performing in particular scenarious
- easier to work with (debugging, testing)
- modular

[Code Sample - Android Architecture Blueprints](https://github.com/googlesamples/android-architecture)
[Code Sample - Blueprint Architecture Samples at a Glance Comparison](https://github.com/googlesamples/android-architecture/wiki/Samples-at-a-glance)

### MVVM - model-view-viewmodel

> separation of concerns - divide your code into classes, each separate, well-defined responsibilities

- UI Controller - activity/fragment
  - responsible for any UI related tasks (displaying views, capturing user input)
  - when button is pressed it's immdeiately pass that information along to a viewmodel
- ViewModel - logic
  - decsion-making, hold specific data needed to display
  - do simple calculations and transformations on that data so that it's ready to be displayed by the ui controller
  - holds your app's UI data. Survives configuration changes.
  - is an abstarct class that you will extend and then implement
  - never create viewmodel manually (it won't save the data), instead use ViewModelProvider
    - `viewModel=ViewModelProvider.of(this).get(GameViewModel::class.java)`
  - navigation should be in fragment
- LiveData
  - an observable data holder class that is also lifecycle-aware
  - only update UI controllers that are actually on-screen
  - Lifecycle awareness - aware of UI controller lifecycle state
  - encapsulation `private _score` and `public score`

Data binding works with viewmodels for livedata and on click listeners.

## Multithreading 

Multiprocessing - multiple hardware processors that each run processess concurrently
Multithreading - to use processors more efficiently the OS can enable an application to create more than one thread of execution within a process

Infrastructure to manage threads
- scheduler - manages priorities and makes sure all the threads get to run and finish
- dispatcher - sets up threads and specifies a context for that to happen. Some conttexts are best for UI and some are specialized to deal with IO operations.

User-facing applications usually has a main thread that runs in a foreground and can dispatch other threads that may run in a background.

On Android, the main thread is a single thread that handles all updates to the UI, calls all click handlers and other UI and lifecycle callbacks.
Main thread = UI thread. It is default thread.

So it is important to not perform long operations on the main thread.
How to avoid:

### a pattern for performing long tasks: callbacks

- start long running tasks on a background thread.
- when a task completes, the callback supplied as an argument is called to inform you of the result on the main thread

drawbacks:
- hard to read and harder to reason about (when used a lot)
  - run at some asynchronous time in the future
- can't be used with some language features, ex. exceptions

### Couroutines
to handle long running tasks elegantly and efficiently

- asynchronous - runs independently from the main execution steps of your program (in parallel/on a separate processor/ while the rest of the app is wait for ex. for input
- non-blocking - the system is not blocking the main/UI thread
- sequential code - compiler will make sure the results of the coroutine are available before continuing or resuming.

Keyword `suspend` makes a function or function type available to coroutines.
When a coroutine calls a function marked for suspend, instead of blocking until that function returns like a normal function call, it suspends exections until the result is ready,  then it resumes where it left off with the result.

Coroutines need
- job - anything that can be canceled. Job can be arranged into parent-child hierarchies so that cancellation of a parent leads to an immediate cancellation of all its children.
- dispather - sends off coroutines to run on various threads
- scope - combines information, including a job and dispatcher, to define the context in which the coroutine runs. Scopes keep track of coroutines 

## Room database

Entity is an object or concept to store in the database. Entity class defines a table, each instance is stored as a table row.
- defines a table and each instance of that class represents a row in a table, and each property defines a column.

Query is a request for data or information from a database table or tables, or a request to perform some action on the data. 
- for getting, inserting and deleting entities

## Network

REST is a common stateless web architecture
RESTful services are web services that offer this arch.
- built using the standard web components and protocols

Request are made to RESTful services in a standardized way via URIs.
Each web srvices requests contains a URI and is transferred to using the same HTTP protocol that's used by web browsers. HTTP request contain an operation to tell the server what to do.
- GET - get/retrieve data from server
- POST/PUT - put new data in the server
- DELETE - delete data from the server

Server response has formatted data
- XML
- JSON

Network layer - the API that the ViewModel uses to communicate with our web service
`network/...ApiService.kt`


## Offline caching

Caching - storing for future use and can be accessed faster
Caching Invalidation means knowing when the data in a cache in not correct anymore.

Ways to save cache:
- using retrofit library
- local database
- files

## Styling

Themes can be used to style every view of your app at once - a light theme and a dark theme. Theme impacts the appearance of every view automatically = themes app.
- core colors of your app
- default font
- apply to all views 
Avoid to design specific elements like headers with the theme. Use for setting the overall feel of your app.

Style is a collection of reusable styling information.
- font weight for specific view
- decalre a small set of common designs to use throughout the app - headers, subheaders, buttons

Atributes are not reusable, so used for one view. Great for custom design.
- margin, paddings, constraints