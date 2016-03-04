**All Version 3 documents should be considered as a DRAFT**

## Test Packages

A unit test is defined in an oracle package.     This document explains how a test can be constructed and used in the unit testing system.    It does not discuss how tests are reported.

There are three procedures that are associated with a test.
* `setup` - Responsible for setting the environment for the given test
* `test`  - Responsible for executing code to test, and calling asserts report test results.
* `teardown` - Responsible for cleaning up after the setup and test results, so the test can execute again without problems.
* All three procedures have no parameters.

### Test Package rules
* A package can have 1 or Many `test` procedures
* A package can have 0 or Many `setup` procedures
* A package can have 0 or Many `teardown` procedures
* A `test` procedure can have 0 or 1 `setup` procedures
* A `test` procedure can have 0 or 1 `teardown` procedures

### Optional Test Metadata
A test can defined the following methods to allow it describe what procedures are `setup`, `test` and `teardown` and how they are associated.

    type record test_definition (
      setup_procedure varchar2(30)
      ,test_procedure varchar2(30)
      ,teardown_procedure varchar2(30)
    );
    type test_definition_list table is table of test_definition;

* `function get_test_list returns ut_types.test_definition_list;`
* `function get_test_prefix returns varchar2;`
* `function get_test_setup_teardown_once returns boolean;`

## Test procedure detection algorithm.

This algorithm adds functionality, but allows tests built under version 2 to work with no changes in version 3.

Parameters
* `prefix varchar2` 
* `setup_tear_down_once boolean`

1. Test checked for `get_test_list` meta data method.   If it exists it is queried and results are used, and other metadata procedure and parameters are ignored.
1. Test checked for `get_test_prefix` meta data method.   If it exists result is used in place of `prefix` parameter
1. Test checked for `get_test_setup_teardown_once` meta data method.   If it exists result is used in place of `setup_tear_down_once` parameter
1. If `prefix' is Null
   1. if a `setup` method is desired it must be named `setup` 
   1. if a `teardown` method is desired it must be named `teardown` 
   1. all procedure with no parameters that are not named `setup` or `teardown` are collected in a list
   1. if `setup_tear_down_once` is true
       1. `setup` procedure associated with first `test` procedure
       1. `teardown` procedure associated with last `test` procedure
   1. else  `setup_tear_down_once` is false
       1. `setup` procedure associated with each `test` procedure
       1. `teardown` procedure associated with each `test` procedure
1. If `prefix' is NOT Null
   1. if a `setup` method is desired it can be named `prefix || setup` if not found it will look for `setup`
   1. if a `teardown` method is desired it can be named `prefix || teardown` if not found it will look for `teardown`
   1. all procedure that start with `prefix` with no parameters that are not named `prefix || setup` or `prefix || teardown` are collected in a list
   1. if `setup_tear_down_once` is true
       1. `[prefix]setup` procedure associated with first `test` procedure
       1. `[prefix]teardown` procedure associated with last `test` procedure
   1. else  `setup_tear_down_once` is false
       1. `[prefix]setup` procedure associated with each `test` procedure
       1. `[prefix]teardown` procedure associated with each `test` procedure

### Test Package Registration

Tests can be registered in the following ways:

* `setup_explict(test_suite varchar2,owner_name varchar2,package_name varchar2,setup_proc_name varchar2,teardown_proc_name varchar2, teardown_proc_name varchar2)`
* `setup_auto_detect(test_suite varchar2,owner_name varchar2,package_name varchar2, deferred_detection boolean default true)`
   * `deferred_detection` defers auto detection algorithm to test run time, otherwise it use at registration time and new methods are ignored at test run time.

### Test Suite Registration

Test suites can be setup to recognized packages in the following ways.

* Auto find packages based of a given set of prefixes.
   * `add_auto_find_package(suite_name varchar2, prefix varchar2);`
   * `remove_auto_find_package(suite_name varchar2, prefix varchar2);`
* Packages can be explicitly added to a suite
   * `add_package_to_suite(suite_name varchar2, package varchar2);`
   * `remove_package_from_suite(suite_name varchar2, package varchar2);`
* Suite can be added to suites
   * `add_suite_to_suite(suite_name varchar2, sub_suite_name varchar2);`
   * `remove_suite_to_suite(suite_name varchar2, sub_suite_name varchar2);`

---

[[Version 3 Roadmap|version 3]]

