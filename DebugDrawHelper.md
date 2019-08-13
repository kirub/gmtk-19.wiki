This is a helper to display in text what state the registered components are in.

## How to use
You need to create an empty GameObject with the DebugDrawHelper component in your scene. By default it's inactive (it will display **- Toggle Debug Draw F1** (where _F1_ is the default key but can be changed) ).
When you toggle it you will be able to see the shortcuts by maintaining _F4_ by default.

## Code
* Implements the **IDebugDrawable** interface with its _void DebugDraw(ref Rect BasePos, float TextYIncrement, GUIStyle Style);_ function
* Call _DebugDrawHelper.RegisterDrawable(gameObject, this);_ in _Start()_
* Call _DebugDrawHelper.UnregisterDrawable(gameObject, this);_ in _OnDestroy()_