** All Version 3 documents should be considered as a DRAFT **

## Test Packages

A Unit Test is defined in an Oracle Package.   

There are three procedures that are associated with a test.
* `setup` - Responsible for setting the environment for the given test
* `test`  - Responsible for executing code to test, and calling asserts report test results.
* `teardown` - Responsible for cleaning up after the setup and test results, so the test can execute again without problems.

### Test Package rules
* A package can have 1 or Many `test` procedures
* A package can have 0 or Many 'setup` procedures
* A package can have 0 or Many 'teardown` procedures
* A `test` procedure can have 0 or 1 `setup` procedures
* A `test` procedure can have 0 or 1 `teardown` procedures


### Optional Test Metadata
A test can defined the following methods to allow it describe what procedures are `setup`, `test` and `teardown` and how they are associated.

**NEED TO FLUSH THIS OUT**

* function get_test_list returns ut_types.test_definition_list;


