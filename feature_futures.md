# Futures.

Say you have a function that takes a while to compute, and you don't want to wait until it is finished.
You want to continue doing other things while the function is computing its result.
You could start using ``threading``, ``multiprocessing`` or perhaps ``concurrent.futures`` from the standard library but when you have Pyro installed you have another option:

Pyro provides a ``Future`` object that lets you easily turn this function in some form of asynchronous call.
The call will be started but runs in the background, and you can retrieve the result once it is finished. 
In the meantime you can do your own business. It's possible to check on the asynchronous result to see if it's done yet.

You can use it for any function within or outside the scope of Pyro itself. 
Pyro does use it for its own async remote calls, which are discussed [somewhere else](feature_async).

A few things to know about:
- *async* here is something else entirely as asynchronous (or non-blocking) I/O and Python's ``asyncio`` module. Don't confuse it with those. In the context here it simply means that the function is running in the background (using a simple worker thread) and that you can grab the result of it later on.
- Pyro's Future class is similar to but not compatible with the [Future](https://docs.python.org/3/library/concurrent.futures.html#future-objects) from the Python standard library.


**Relevant references:**
- [documentation](https://pythonhosted.org/Pyro4/tipstricks.html#future-functions)
- [the "futures" example](../tree/master/examples/futures)


### Example code:

```python
import time
import Pyro4


def slow_function(a, b):
    time.sleep(4)  # assume this is a function that takes some time to compute.
    return a+b


def completion_callback(value):
    print("[Callback! The result seems to be ready: {0}]".format(value))
    return value * 2  # can do additional processing on the result from the future


print("Calling function normally. Notice the time it takes to complete...")
result = slow_function(4, 5)
print("Result:", result)

print("\nCalling function using Future.")
func = Pyro4.Future(slow_function)
result = func(4, 5).then(completion_callback)

print("We can continue right away and do other stuff while the result is being calculated!")
time.sleep(1)
print("Is the result already available?", result.ready)
print("Wait max. 1 second, is it available then?")
print(result.wait(1))
print("Getting the result once it's ready...")
print("Result:", result.value)
```

Output:
```
Calling function normally. Notice the time it takes to complete...
 <...delay...>
Result: 9

Calling function using Future.
We can continue right away and do other stuff while the result is being calculated!
Is the result already available? False
Wait max. 1 second, is it available then?
  <...delay...>
False
Getting the result once it's ready...
  <...delay...>
[Callback! The result seems to be ready: 9]
Result: 18
```
