For this project, software engineering principles have been employed. All the methods used are based on the EPFL lecture on Software Engineering of [Prof. George Candea](https://dslab.epfl.ch/people/candea/). The [repo](https://github.com/sweng-epfl/public) of the course can be taken as a reference. 

# Git

## Branches

## Commit Messages

# Testing

## Test Framework

For testing the code, the framework pytest is used. To run the tests the following code has to be run:

```
poetry run python -m pytest
```

To create a coverage report, i.e how much of the code was actually tested with the test functions, the package coverage.py is used. With the following command the code is tested an a coverage report is created.

```
poetry run python -m pytest
```


# Async
This software, designed to operate in the backend of a REST API server, prioritizes responsiveness in all function calls. Since the system interfaces with multiple hardware devices, it's crucial to avoid I/O bound conditions - situations where the computation is stalled by waiting for input and output.

The Python package AsyncIO enables us to handle such situations efficiently by doing concurrent computation. The asyncio library uses the async/await syntax. The Keyword `async` is used to declare a function as a "coroutine function". This means that the function will return a coroutine object, which can be awaited, yielding control back to the event loop, which can then handle other tasks. The keyword `await` is used in front of a coroutine with the intent to suspend the execution of the coroutine until the awaited coroutine completes. This allows other operations to run in the meantime.

One Downside of this approach is that `__init__` functions of objects cannot be a coroutine. This can be bypassed by using a classmethod to initialize the object

```python

@classobject
async def build(cls):
   ...

```

## GRBL Interface
We leverage the pyserial-asyncio package for the GRBL interface, which enables asynchronous function calls by wrapping the PySerial. Specifily the function `open_serial_connection` has been used. The documentation for this is missing on the official [documentation website](https://pyserial-asyncio.readthedocs.io/en/latest/api.html), but it can be found in the [github repository](https://github.com/pyserial/pyserial-asyncio/blob/master/documentation/api.rst) of the source code.

## Dynamixel Interface
For the Dynamixel interface, we've used the already implemented dynamixel-sdk. Consequently, the pyserial-asyncio module could only be utilized with a complete rewrite of the dynamixel-sdk. To navigate this, we've encapsulated all dynamixel-sdk functions within a `loop.run_in_executor` - an effective method to run blocking code on a separate thread.

# Continous Development


The continuous integration pipeline is run on CircleCI


