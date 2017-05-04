Variables in OpenBOR are weakly typed as opposed to strong type. By weak type, we we mean the engine handle's typing for you, and will assign variable types based on the data the contain or the assigning statement. There are advantages and drawbacks to this model.

In any case, there may be times when you want to know what type OpenBOR has assigned to a variable and act accordingly. To do so, use the _typeof()_ method as follows.
````
int type = typeof(mixed <variable>);
````

The _typeof()_ method will return one of the following constants.
| Type       	| Notes                                                                                                                                                                                                                                                                                         	|
|------------	|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------	|
| VT_DECIMAL 	| Floating point decimal. In OpenBOR, all floats must be complete. That is, **0.1** is a valid decimal, **.1** is not.                                                                                                                                                                          	|
| VT_EMPTY   	| The variable contains no value at all or is undefined.                                                                                                                                                                                                                                        	|
| VT_INTEGER 	| A whole numeric value. Probably the most common type.                                                                                                                                                                                                                                         	|
| VT_PTR     	| Pointer to a memory address. Pointers are typically used to reference objects (ex. An entity) or collections of items. They are confusing to learn for beginners, but extremely powerful in the right hands.                                                                                  	|
| VT_STR     	| Any arbitrary collection of characters. This sentence is a string. In OpenBOR script, all variables have a maximum length of 64 characters (remember spaces are characters), but that really only matters for strings. If a string exceeds 64 characters, the excess is truncated and lost.   	|