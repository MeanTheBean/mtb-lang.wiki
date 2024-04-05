#Values
A value is a data type that can be passed into a function or stored in a variable

##Basic Values
Coming soon


_sysput:

A Simple function to print stuff to the console

```_sysput <data>```
Example: ```_sysput v.Hello, World```

Output: ```Hello, World```

_mkvar:

Adds a variable in the global context

```_mkvar <variable name>```
Example: ```_mkvar my_var```

_vardata:

Sets the data of a variables

```_vardata <variable name> <data>```
Example: ```_vardata my_var v.Hello```

_sysgrab:

Takes input from terminal

```_sysgrab <variable> <printed data>```

_reqver:

Sets the required version for the program

```_reqver <version>```
Example: ```_reqver 0.1.4```

_clearcon:

Clears the terminal

```_clearcon 1```

_proghalt:

Temporarily halts the program

```_proghalt <seconds>````
Example: ```_proghalt v.3```

_endprog:

Stops the program

```_endprog 1```

_raisee:

Raises an error

```_raisee <error>```
Example: ```_raisee Failed!```
Output: ```ERROR: Failed!```