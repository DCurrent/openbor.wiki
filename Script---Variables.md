Variables are the building blocks of any script. **--Under Construction--**

In OpenBOR script, all variables have a maximum length of 64 characters (remember spaces are characters). Anything beyond the 64'th character is truncated and lost. In practice, this limitation only applies to strings.

# Scope

# Types

Variable type decribes the kind of data the variable contains, and how it will behave when interacting with logic expressions. Variables in OpenBOR are weakly typed as opposed to strong type. By weak typed, we we mean the engine handles typing for you, and will assign or reassign variable types automatically. There are advantages and drawbacks to this model.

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