somm stuff ripped out of [Issue 10](https://github.com/utPLSQL/utPLSQL/issues/10)
and testing wiki editing from [Issue 12](https://github.com/utPLSQL/utPLSQL/issues/12)

please trash as necessary

### New Features

* Split functionality into core and add-ons.
* Include code coverage in core.
* Functional ad-hoc assertion (outside of Test Suite).
* Simplified repository
* Defined upgrade path from latest v2
* PL/SQL driven testing.
* Unit testing non-package objects like table triggers

### Features Being Removed

* Move legacy (v2) functionality into an add-on.
* Optional “prefixes” on names - Prefixes can optionally be defined.  Prefixes will limit test cases to those with the prefix.
* Optional setup and teardown procedures - Setup and teardown procedures can be used if prefixes are defined.  The "per method setup" parameter is also available to control startup and teardown timing.
* No pre­setup of TestSuite/TestCase configuration - Pre­setup of TestSuite/TestCase configuration would/could be an option in an add-on.  The core would not have provisions for any kind of presetup.  All core configuration is done in the PL/SQL package that drives each TestSuite, or as a utplsql.run procedure parameter.
* Support for current Oracle database versions only - Current releases of utPLSQL should support the oldest available database version from Oracle. That would limit current functionality to Oracle XE 11gR2. Any testing of features beyond those capabilities would/could be available in "add-ons".
* No single step installation (Simplicity over convenience)

### Application of SOLID

Ultimately I took the following design ideas an principles when coding my proposal.

* Each Package has a single focus area. ("S"OLID) It should not do too much.
* Dependancies where possible should be passed in. (SOLI"D") Example: Don't select from the db if it can be passed in from another package.
* Interfaces can be developed with a implied contract that a package will have a given set of methods that have the correct parameters. "Tests", "Reporters" use this concept. (SO"L"ID)
* Interface should be be developed as needed, and be as specific as needed instead of having a single type that defines all dynamic code. Currently I have "tests" and "reporters", and like your concept. (SOL"I"D)
* Security must be reviewed all the time. For example EXECUTE IMEDIATE is a potential SQL injection security hole, validate everything before putting it in the Dynamic SQL statement.
* Avoid PackageA referencing PackageB, and PackageB referencing PackageA. I maintain code like this and it's a nightmare of spaghetti. I have found having a "types" package is critical reducing the possibility of this. Also when this occurs you typically have not followed ("S"OLID)
* DMBS_Output should only occur when user of the system asks for it.
* Our code should not impact the code that is being tested. So avoid Commit or Rollback.
* Tests should not silently fail to run. (v2 currently can happen if test packages are invalid)
* Since there is no inheritance i can't see out the Open-Close principal could be applied (S"O"LID)