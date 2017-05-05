Variables are the building blocks of any script. **--Under Construction--**

In OpenBOR script, all variables have a maximum length of 64 characters (remember spaces are characters). Anything beyond the 64'th character is truncated and lost. In practice, this limitation only applies to strings.

# Types

Variable type describes the kind of data the variable contains, and how it will behave when interacting with logic expressions. One of the fundamental differences between C and OpenBOR Script is that variables in OpenBOR Script are weakly typed as opposed to strong typed. By weak typed, we we mean the engine handles typing for you, and will assign or reassign variable types automatically. 

The obvious advantage to this model is not having to worry about type, but it does mean you need to be wary of what's going on. Take a look at this example.

````
int i;

i = 0;

i = i + " is a string"; 
````

In C, this would never work. You'd get a nasty typing error and the application would not compile. But in OpenBOR script, the engine simply reassigns _i_ to a string type, and _i_ is now _"0 is a string"_. It's simple to work with at first, but be careful you don't let it ruin your logic expressions.

In any case, there may be times when you want to know what type OpenBOR has assigned to a variable and act accordingly. To do so, use the _typeof()_ method as follows.
````
int type = typeof(mixed <variable>);
````

The _typeof()_ method will return one of the following constants.

| Type       | Notes                                                                                                                                                                                                                                                                                         |
|------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| VT_DECIMAL | Floating point decimal. In OpenBOR, all floats must be complete. That is, **0.1** is a valid decimal, **.1** is not.                                                                                                                                                                          |
| VT_EMPTY   | The variable contains no value at all or is undefined.                                                                                                                                                                                                                                        |
| VT_INTEGER | A whole numeric value. Probably the most common type.                                                                                                                                                                                                                                         |
| VT_PTR     | Pointer to a memory address. Pointers are typically used to reference objects (ex. An entity) or collections of items. They are confusing to learn for beginners, but extremely powerful in the right hands.                                                                                  |
| VT_STR     | Any arbitrary collection of characters. This sentence is a string. |

# Scope

## Inline

Inline variables are variables you define inside a given function without specifying the scope. They are unique to that function and only that function. Inline vars are destroyed as soon as the function is finished.

````
function somefunction()
{
     int name = value;
}
````

## Local

````
setlocalvar(mixed <key>, mixed <value>);
mixed var = getlocalvar(mixed <key>);
````

Local vars can be a little confusing to understand, but they are quite powerful once mastered and are often much better suited for the job than global vars. A local variable is global to all functions within a given individual script instance, and remains persistent until the script is destroyed. For those familiar with object oriented programming, local vars could be considered analogous to class variables.

For example, if you declare a local var in one entity's animation script, that variable is now available to all functions inside that entity's animation script. Since animation scripts stay loaded as long as the entity does, the script var will then remain until the entity is removed from play, even after the function that declared it finishes.

In practical terms, local vars are ideal for transferring information between functions in a script without using tons of parameters or global level variables. They also are perfect for temporary storage of information across multiple instances of a function(s). The best part is that you don't have to worry about clean up since the engine will do it for you.

````
main()
{
    // Set local var.
    hello();

    // Print local var to log.
    print_log();
}

function hello()
{
     setlocalvar("test_localvar", "Hello world!");
}

function print_log()
{
     void test = getlocalvar("test_localvar");

     // Print "Example: Hello world!" to log.
     log("\n Example: " + test);  

}
````

OpenBOR script includes several predefined local vars. One of the more common examples is getting the entity that called an animation script:

````
function somefunction()
{
     void entity = getlocalvar("self");
}
````

## Entity 

````
setentityvar(void <entity>, mixed <key>, mixed <value>)
mixed var = getentityvar(void <entity>, mixed <key>)
````

Entity variables are attached to an entity pointer. They occupy the global scope, and so are available to any function, anywhere, anytime. This makes them invaluable for storing information about a given entity, for adding special effects, binds, and so on. Entity vars remain until manually removed or the engine is shut down, even if the entity is destroyed. It's therefore important to ensure they are freed or you will waste memory. You could also find yourself with unexpected results should another entity be assigned the same pointer as the old one.

````
function somefunction()
{
     void entity  = getlocalvar("self");

     setentityvar(entity, "birthdate", "2004-01-01");
}
````

## Globalvars

````
mixed var = setglobalvar(mixed <key>, mixed <value>);
getglobalvar(mixed <key>);
````

As their name implies, global vars occupy the global scope. They are tied to nothing aside from the <key> used to identify them, and once defined, they are available to all functions in all scripts at all times. Global vars are even persistent through game saves, so turning off the engine is not always enough to get rid of them. This later caveat can be very powerful if used correctly, but if not accounted for it could introduce serious bugs into your scripts. 

Global vars are extremely potent and versatile, but you should think of them as a last resort rather than a go to. It is best practice to limit yourself to the scope you absolutely need for a given task, and save global vars for the jobs only they can do.