For this project, software engineering principles have been employed. All the methods used are based on the EPFL lecture on Software Engineering of [Prof. George Candea](https://dslab.epfl.ch/people/candea/). The [repo](https://github.com/sweng-epfl/public) of the course can be taken as a reference. 

# Git

Git is an essential tool in our development workflow. We adopt the following best practices to ensure a clean, organized history and avoid conflicts.

## Branches

Our repository should always be in a release-ready state, so we follow a branching model.

1. **Master/Main Branch**: The main branch represents the official project history. All commits on the main branch in its default state are always deployable.

2. **Development Branches**: To avoid any untested or unstable updates being committed to the main branch, all development work should be done on individual branches. These branches can be specific to a feature, issue, or hotfix. For example, a new feature should have its own branch off the main branch. Once the feature is complete, it can be merged back into the main branch.

3. **Branch Naming Convention**: Please follow a consistent branch naming convention to help keep track of different branches. The naming could be something like `<type>/<short-description>`, for example, `feature/user-login`.

4. **Pull Requests (PR)**: Changes made on development branches should be merged into the main branch through a pull request. A pull request allows other team members to review the changes and provide feedback before the merge. Only after the changes have passed all tests they should be merged into the main branch.

## Commit Messages

Clear and concise commit messages are crucial to maintaining a clean and understandable history. Each commit should be a self-contained change with a descriptive message. 

Here are some best practices:

1. The first line should be a short summary of the changes (50 characters or less), followed by a blank line and then a more detailed explanation if necessary.
2. Use the present tense ("Add feature" not "Added feature").
3. Use the imperative mood ("Move the cursor to..." not "Moves cursor to...").
4. Reference issues or pull requests liberally after the first line.

# Testing

To ensure the high quality of our codebase, we adhere to a test-driven development (TDD) model. This means that before implementing any new feature or making any changes, developers should write tests to define the desired behavior of the function or application.

Here's how it works:

1. **Write a test**: For any new feature or function, begin by writing a test that specifies and validates what the code must do.

2. **Run all tests**: After writing the test, run all tests to ensure the new test fails. This confirms that the new code still needs to be created and that the test isn't mistakenly passing.

3. **Write the code**: Write the minimal code required to pass the test. The code might not be perfect, but it should pass the test.

4. **Run tests again**: After the code is written, run the tests again. If they pass, the code works as expected.

5. **Refactor code**: Review your code and consider if it can be improved. Please ensure that changes made during refactoring do not cause the test to fail. 

Repeat this cycle for every new feature or update. Tests should be performed frequently and thorough feedback should be given with each pull request before the code is merged into the main branch. This TDD approach ensures that we maintain a high-quality, stable codebase that can be safely and confidently developed further.




# Testing Framework

We utilize the pytest framework for code testing. To execute these tests, you'll need to run the following command:

```bash
poetry run python -m pytest
```

To generate a coverage report, which determines the extent of our code scrutinized by our tests, we make use of the coverage.py package. The following command is required for running the tests and subsequently creating a coverage report:

```bash
poetry run pytest --cov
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




