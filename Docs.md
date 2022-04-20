# zono.Queue
zono.Queue adds a class which inherits from the standard list class. it behaves like a normal list but with one exception: an arbitrary limit is defined when the object is created and when this limit is reached the first element is removed and the new element is added this means the lists size cannot exceed the limit. This is useful for example you are adding undo/redo to your app and would like a maximum of 30 changes to be stored
```py
import zono.Queue

q = zono.Queue.Queue(5)
for i in range(7):
    q.append(i)
print(q)
```
Output:
```
[2, 3, 4, 5, 6]
```

# zono.colorlogger
zono.colorlogger implements a few functions that print logs to the console 
```py
import zono.colorlogger as cl

cl.log('Test log')
cl.info('Test info')
cl.major_log('Major info') #gets attention in the console
cl.error('Test error')
```
Output:

<img width="570" alt="image" src="https://user-images.githubusercontent.com/70270428/164168102-92cbc3d4-7187-4ca9-a687-e96bab85f917.png">


# zono.mac_vendor
zono.mac_vendor is a simple function that gets the vendor of a mac address the vendor list is locally stored in a text file
```py
import zono.mac_vendor
mac_lookup = zono.mac_vendor.MacLookup()
print(mac_lookup.lookup('00:09:0f:09:00:12'))
```

Output:
```
Fortinet Inc.
```

# zono.cli
zono.cli is the largest part of zono it is a command line interface application framework it allows for easy creation of application which run in the console with many subcommands modules and more. This framework provides functions that allow easy auto-completion 
## zono.cli.Application()
this class is the main class for the application 
> ### get_command
> get_command(command)
>
> Returns a command instance that is registered in the application returns None if not found

> ### add_module
> add_module(module)
>
> registers a Module in to the application 

> ### is_event
> is_event(event)
>
> returns weather an event is registered or not

> ### register_event
>register_event(event,func)
>
> manually registers an event event is the event name the function is the function that should be called when the event is called

> ### event
> @event(event_name=None)
>
> shortcut method to register an event name is optional and defaults to the function name

> ### run_event
>run_event(event,*args,**kwargs)
>
> runs the specified event

> ### deafault_indentation
> deafault_indentation(*ind,lock=False)
>
> specifies which module the app should start in
>
> if lock is set to true the application will be locked to one module

> ### module
> module(name,description)
>
> creates a module adds it to the application then returns the module

## Module
A module is a group of commands 

> ### command
>@command(name=None,description='',aliases=[])
>
> Registers a command into the module name is optional and defaults to the function name
> if aliases are provided duplicates will be created with the alias name

## Command
A command is a function wrapper with some extra features 

> ### error
>@error()
>
> registers an error handler for a command this is ran when an exception is raised inside a command 

> ### completer
>@completer()
>
>registers a auto-completer for a command this is ran when a command name is typed and then tab is pressed for example
>if the user types play and then pressed tab the function will be called this function should return a list of possible completions 
```py
def completer(ctx):
    return ['snake','pong','tetris']
```


## Application events
An event can only be set to one function

> ### on_input
> this is ran when the user inputs a string

> ### on_quit
> this is ran on quit 

> ### eof 
> this is ran on an eof interrupt

> ### command_not_found 
> this is ran when a command is not found

> ### indentation_changed 
> this is ran when the indentation is changed and when a module is opened

> ### on_command_error 
> this is ran when a command encounters an error 
>
> this event is only ran when the command which encounters an error does not have a separate error handler 

> ### on_event_error 
> this is ran when an error occurs in an event 

> ### ctrl_c_event 
> this is ran when the user presses ctrl+c

## Context
> ### app 
> An instance of the application 

> ### args
>
>the arguments passed in to the context this will be a list
>
>if this is for a completer function it will be the current input

> ### store
>
> This is a dictionary which can store anything that is related to the current state of the application

>### Completers 
>if the context is called from a completer function it will have 2 extra attributes 

> ### MatchCompleter
> this should be returned from the completer function this signifies that the current input must match for it to complete

> ### NoMatchCompleter
> this will match no matter the input 

