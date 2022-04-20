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
cl.error('Test error')
cl.info('Test info')
cl.major_log('Major info') #gets attention in the console
```