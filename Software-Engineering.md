For this project, software engineering principles have been employed. All the methods used are based on the EPFL lecture on Software Engineering of [Prof. George Candea](https://dslab.epfl.ch/people/candea/). The [repo](https://github.com/sweng-epfl/public) of the course can be taken as a reference. 

# Git

## Branches

## Commit Messages

# Testing



## Test Framework

For testing the code, the framework pytest is used. To run the tests the following code has to be run:

```bash
poetry run python -m pytest
```

To create a coverage report, i.e how much of the code was actually tested with the test functions, the package coverage.py is used. With the following command the code is tested an a coverage report is created.

```bash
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

# CI/CD

Continuous Development (also known as Continuous Integration and Development or CI/CD) is a modern software development practice where developers integrate their changes back to the main branch as often as possible, typically multiple times a day.

The primary goals of Continuous Development are to catch issues early, reduce integration problems, and enable rapid delivery of software features. The process typically involves building the code, running unit and integration tests, and deploying the software to a staging or production environment automatically or with minimal manual intervention. The following tools have been used for CI.

## [CircleCI](https://circleci.com/)
The purpose of CircleCI is to run the CI/CD pipeline whenever new code is pushed to the repository. 

If the code is pushed to a development branch, the tests are run, and a test report is created. If the code is pushed to the main branch also, a docker image is created and pushed to the GitHub docker registry for deployment.   


## [Code Climate](https://codeclimate.com/)
Code climate is used to check for any code smells. Code smells indicate potential issues in the source code that may not be bugs but hint at deeper problems in the system. They usually signify that the code might need refactoring and optimization to improve readability, maintainability, and extensibility.

The second purpose of Code Climate is to digest the test reports and create a test coverage badge for the GitHub page.

[![Test Coverage](https://api.codeclimate.com/v1/badges/755d3fbdd32b369d58ae/test_coverage)](https://codeclimate.com/github/AutoMateEPFL/robot-interface/test_coverage)




