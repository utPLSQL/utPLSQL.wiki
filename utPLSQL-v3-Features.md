This wiki page started from discussion of [Version 3 Design Proposal](https://github.com/utPLSQL/utPLSQL/issues/10)

# New Features

## Split functionality into core and add-ons.
## Include code coverage in core.
## Functional ad-hoc assertion (outside of Test Suite).
## Simplified repository
## Defined upgrade path from latest v2
## PL/SQL driven testing.
## Unit testing non-package objects like table triggers

# Features being removed

## Move legacy (v2) functionality into an add-on.
## Optional “prefixes” on names
Prefixes can optionally be defined.  Prefixes will limit test cases to those with the prefix.
## Optional setup and teardown procedures
Setup and teardown procedures can be used if prefixes are defined.  The "per method setup" parameter is also available to control startup and teardown timing.
## No pre­setup of TestSuite/TestCase configuration
Pre­setup of TestSuite/TestCase configuration would/could be an option in an add-on.  The core would not have provisions for any kind of presetup.  All core configuration is done in the PL/SQL package that drives each TestSuite, or as a utplsql.run procedure parameter.
## Support for current Oracle database versions only
Current releases of utPLSQL should support the oldest available database version from Oracle. That would limit current functionality to Oracle XE 11gR2. Any testing of features beyond those capabilities would/could be available in "add-ons".
## No single step installation (Simplicity over convenience)