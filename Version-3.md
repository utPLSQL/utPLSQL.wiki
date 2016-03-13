**All Version 3 documents should be considered as a DRAFT**

Table of Contents

* [Introduction](#introduction)
* [New Features](#new-features)
* [Features Being Removed](#features-being-removed)
* [Design Goals](#design-goals)
* [Code Refactoring](#code-refactoring)

### Introduction

This is currently the working document on results of discussions, and can and will change at any time.
If you would like a feature added to utPLSQL please post it as an issue and then after discussion we can reference it here.

Most of this content has come from discussion on [Issue 10](../issues/10).   Other issues that generated content are linked on that specific item.


### New Features
* New [[Unit Test Specification|Version 3 Unit Test Specification]] backward compatible with version 2 tests.
  * Support of Optional Test Metadata 
  * New `setup`, `test`, and `teardown` detection algorithm
* Split functionality into core and add-ons.
* Include code coverage in core.
* Functional ad-hoc assertion (outside of Test Suite).
* Simplified repository
* Defined upgrade path from latest v2
* PL/SQL driven testing.
* Unit testing non-package objects like table triggers

### Features Being Removed

* **Legacy (v2) Functionality** - Move legacy (v2) functionality into an add-on.
* **Required “prefixes” on names** - Prefixes can optionally be defined.  Prefixes will limit test cases to those with the prefix.
* **Required setup and teardown procedures** - Setup and teardown procedures can be used if prefixes are defined.  The "per method setup" parameter is also available to control startup and teardown timing.
* **Pre­setup of TestSuite/TestCase configuration** - Pre­setup of TestSuite/TestCase configuration would/could be an option in an add-on.  The core would not have provisions for any kind of presetup.  All core configuration is done in the PL/SQL package that drives each TestSuite, or as a utplsql.run procedure parameter.
* **Compatibility with older Oracle database versions** - Current releases of utPLSQL should support the oldest available database version from Oracle. That would limit current compatibility to Oracle XE 11gR2. 
  * Any testing of features beyond those capabilities would/could be available in "add-ons".
  * Current releases of utPLSQL should support all editions.. enterprise, standard and XE.
* **Single step installation** - Replace the very complex installation script with simpler scripts.  Each add-on has it's own installation requiring multiple installation steps. (Simplicity over convenience)

### Design Goals 

Although this list does have some "Features" this sections goal is to define lower level design goals to keep the code clean and easier to maintain.

* Code Formatting is consistent ([Issue #11](../issues/11) to discuss style options)
* Developer Tracing (if needed) will be done with a compiler define. (Need to decide the name)
* No DBMS_Output calls without tester/API user requesting them.
* No Side effects.  Tests should not alter the behavior of the test. (Avoid Commit or Rollback.)
* Plug in architecture used for add-ins and different reporting mechanisms.
* Self Tests developed for the majority of the product. (Build Server portion [Issue #13](../issues/13))
* Friendly to databases with tight security permissions.
* Security must be reviewed all the time. For example EXECUTE IMMEDIATE is a potential SQL injection security hole, validate everything before putting it in the Dynamic SQL statement.
* Easy Upgrade Path from Version 2
* Tests should not silently fail to run. (v2 currently can happen if test packages are invalid)
* API is self documenting (i.e. External Tool that can produce documentation)  [Issue #12](../issues/12)
* Avoid PackageA referencing PackageB, and PackageB referencing PackageA. 


Although [SOLID](https://en.wikipedia.org/wiki/SOLID_(object-oriented_design)) is OOP concept we are applying what we can to procedural PL/SQL code.

* "S"OLID - Each Package has a single focus area.  It should not do too much.
* S"O"LID - Since there is no inheritance we can't see how to use the Open-Close principal.
* SO"L"ID - Interfaces can be developed with a implied contract that a package will have a given set of methods that have the correct parameters. "Tests", "Reporters" use this concept. 
* SOL"I"D - Interfaces should be be developed as needed, and be as specific as needed instead of having a single type that defines all dynamic code. Currently I have "tests" and "reporters", and like your concept. 
* SOLI"D" - Dependencies where possible should be passed in.  Example: Don't select from the db if it can be passed in from another package.

### Code Refactoring

Below is a list of the planned refactoring and what will be happening with each.   This is currently a work in progress an will change over time.    It however is critical to define how a [[test is defined|Version 3 Unit Test Specification]]

* [[Assertions|Version 3 Assertions Refactoring]]
* [[Test Execution|Version 3 Test Execution Refactoring]]
* [[Suite Management|Version 3 Suite Management Refactoring]]
