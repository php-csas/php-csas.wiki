# How To Run Our Tests
Running our tests is consistent with mainline PHP quality assurance guide lines. We use the [phpt](https://qa.php.net/write-test.php) testing format to develop our testing suit. To run our tests simply, from the directory of our extension type:
`$ make test`
And that will run our phpt testing suite.

Additionally, to gauge the impact of our performance, we have equipped our demonstrations with a profiler accessible via web grind. To use the profile, simply run you're php app as normal from the demo files. When you want to view the profile results type the following into your web browser:
`http://hostname.com/webgrind`
to bring up the webgrind profiler UI. Then select a run from the drop down menu in the upper right hand corner and click update.
This will display a profile of your function calls in your PHP app as well as the active CPU time.
# Our Test Results
Our test suite covers all modified PHP functions. These functions had to be modified to automate our sanitation without any change in user coding behavior. As such, our test suite primarily deals with string and I/O operators to make sure that potentially dangerous strings are tracked throughout the program. As of now, all modified functions have been tested via a phpt test.
Additionally, our test suite also covers our implemented sanitization functions, making sure that they escape the appropriate characters. As of now, all fully implemented sanitization functions have been tested successfully.

From our profiler, we were able to determine that heavy use of potential XSS attacks on our demo site only resulted in a 1.9x increase in active CPU time over the site not running our extension. This was well within our project scope which specified no greater than a 4x increase in active CPU time.

# Contributing Test Coverage
You can contribute to our test suite in two primary ways:
Expanding code coverage:

1. Build a code coverage report using [gcov](https://wiki.php.net/doc/articles/writing-tests). This will help you get a better idea of what parts of our still need to be tested.

2. Design a phpt test to isolate one of the uncovered sections of the extension. Currently this includes several parts of the html parser.

3. Run the coverage report again with your test. If it expands the code coverage of the application, then please add it to the extension's test folder.

Fixing a bug:

1. Find a known bug raised as an issue to this extension.

2. Design a test to isolate that bug, expecting to receive the output you would if the section wasn't bugged.

3. Run the test to see if it reproduces the bug.