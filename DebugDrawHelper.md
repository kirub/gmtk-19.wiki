Below will use all default keyboard shortcuts of the Helper, these shortcuts can be tweaked on the component.

## What is it?
The **DebugDrawHelper** is used to display states of GameObjects and its components in order to see what is going on and to be able to debug more easily.

## How to use?
You just need to create an empty GameObject with the DebugDrawHelper component in your scene. Everything is displayed in the top left of the screen.

When you launch the game, it's inactive by default. It will display **- Toggle Debug Draw F1**.

When you activate the Helper, you can display the shortcuts by maintaining **F4**.

You have 2 states for the Helper (you can switch between the states with **F2**) :
* The displayed objects and their info
* The list of registered objects to select which one to be displayed

### Displayed Objects
You have 3 available modes (switch between them with **F3**) :
* All: will display all registered objects
* None: will display no objects
* Selected: will display only selected objects

You can navigate in the list with **Up**/**Down** and change page with **Left**/**Right**.
To toggle the info display of an object press **Return**.

### List of registered objects
You can navigate in the list with **Up**/**Down** and change page with **Left**/**Right**.
To toggle the selection of an object press **Return**.

## Code
* Implements the **IDebugDrawable** interface with its _void DebugDraw(ref Rect BasePos, float TextYIncrement, GUIStyle Style);_ function
* Call _DebugDrawHelper.RegisterDrawable(gameObject, this);_ in _Start()_
* Call _DebugDrawHelper.UnregisterDrawable(gameObject, this);_ in _OnDestroy()_

You can give it any gameObject you want, it will put every component with the same registered gameObject in the same display.