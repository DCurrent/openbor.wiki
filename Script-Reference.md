This is a guide to general scripting concepts in OpenBOR. Specfic functions and property instructions are mostly found along side the instructions for that item.

# Collections

Collections are groups of child properties attached to a parent property in a one to many relationship. For example, a single level might have one or more holes defined for you to fall into. To access a specific item in a collection, you must break down step by step from parent to child, and then to instance. 

## Use Case & Walk-through

### The Basics

#### Getting Started

For our example case, let's use hole access. 

1. For the first step, we'll assume that the hole we're after is in the current level. So all we need to do is call our get level property function with a blank level handle (more on handles below) and the property constant we want.
````
void hole_collection;
hole_collection = get_level_property(NULL(), openborconstant("LEVEL_PROP_HOLE_COLLECTION"));
````
The engine has now populated _hole_collection_ with a handle that refers to the collection of holes that belong to this level. Handle is just a bit of nomenclature we use for what is really called a pointer. If you are familiar with C, or C++ at all this is old hat. If not, don't worry about it. All you need to know is _hole_collection_ is the collection of holes. 

2. Now we need to get a handle for an individual hole in the holes collection. Collections are just arrays of handles to individual items, so all we need is an index. For this exercise, we'll assume that the first hole is the one we want. Remember that in script, items are 0 indexed, so the first hole is 0, not 1. Let's see this in action.
````
void hole_instance;
hole_instance = get_hole_instance(hole_instance, 0);
````
See how it works? The get hole instance function gives us the handle to the first hole in the collection of holes. 

3. Now that we have a handle to the individual hole, we can use that handle to access and manipulate its properties. Let's get the hole's X position in the level.
````
int pos_x;
pos_x = get_hole_property(hole_instance, openborconstant("HOLE_PROP_POSITION_X"));
````
4. Alright, so we got a property, why not modify it too? That's no problem. We already have the handle, so all that remains is to call the function and insert a new value.

````
pos_x += 10; // Increase by 10 pixels forward.
set_hole_property(hole_instance, openborconstant("HOLE_PROP_POSITION_X"), pos_x);
````
So we took the x position from earlier, added 10 to it, and set that as the new value for our hole instance.

#### Putting It Together

Let's see what our example case looks like all put together.

````
void hole_collection;   // Collection of holes.
void hole_instance;     // Single hole instance.
int pos_x;              // X position.

// Get hole collection of current level.
hole_collection = get_level_property(NULL(), openborconstant("LEVEL_PROP_HOLE_COLLECTION"));

// Get the first item from hole collection.
hole_instance = get_hole_instance(hole_instance, 0);

// Get the X position of hole.
pos_x = get_hole_property(hole_instance, openborconstant("HOLE_PROP_POSITION_X"));

// Add 10 to the hole position.
pos_x += 10;

// Apply new position to the hole.
set_hole_property(hole_instance, openborconstant("HOLE_PROP_POSITION_X"), pos_x);
````
Not bad ehh? It takes us a couple of steps to get down to the item we want to modify, but like any variable, once we have the item handle it can be reused until the script instance is terminated. But that's just scratching the surface. What happens if we aren't sure which hole we want to mess with, or maybe we just want to mess with all of them. Move onto [Iteration](#iteration) and let's find out!

### Advanced

#### Iteration

There will be times when we just aren't sure which item in the collection we need. Maybe we're looking for one with a specific name or other property. Maybe we just want to do something to all of them. This is where iteration comes in. Remember how earlier we talked about collections being indexed arrays? All you need is a counter variable and the number of items in a collection, and you are ready to get started.


