This is a guide to general scripting concepts in OpenBOR. Specfic functions and property instructions are mostly found along side the instructions for that item.

# Collections

Collections are groups of child properties attached to a parent property in a one to many relationship. For example, a single level might have one or more holes defined for you to fall into. To access a specific item in a collection, you must break down step by step from parent to child, and then to instance. 

Let's use hole access as an example. 

1. For the first step, we'll assume that the hole we're after is in the current level. So all we need to do is call our get level property function with a blank level handle (more on handles below) and the property constant we want.
````
void hole_collection;
hole_collection = get_level_property(NULL(), openborconstant("LEVEL_PROP_HOLE_COLLECTION"));
````
The engine has now populated _hole_collection_ with a handle that refers to the collection of holes that belong to this level. Handle is just a bit of nomenclature we use for what is really called a pointer. If you are familiar with C, or C++ at all this is old hat. If not, don't worry about it. All you need to know is _hole_collection_ is the collection of holes. 

2. Now we need to get a handle for an individual hole in the holes collection. Collections are just arrays of handles to individual items, so all we need is an index. For this exercise, we'll assume that the first hole is the one we want. Remember that in script, items are 0 indexed, so the first hole is 0, not 1. Let's see this in action.
````
void hole_instance;
hole_instance = get_hole instance(hole_instance, 0);
````
See how it works? The get hole instance function gives us the handle to the first hole in the collection of holes. 

3. Now that we have a handle to the individual hole, we can use that handle to access and manipulate its properties. Let's get the hole's X position in the level.
````
int pos_x;
pos_x = get_hole_property(hole_instance, openborconstant("HOLE_PROP_POSITION_X"));
````
int pos_x


