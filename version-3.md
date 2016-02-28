somm stuff ripped out of #10
and testing wiki editing from #12

please trash as necessary

### New Features

* Split functionality into core and add-ons.
* Move legacy (v2) functionality into an add-on.
* Include code coverage in core.
* Functional ad-hoc assertion (outside of Test Suite).
* Simplified repository
* Defined upgrade path from latest v2
* PL/SQL driven testing.
* Unit testing non-package objects like table triggers

### Features being removed

* No required “prefixes” on names
* No required setup or teardown procedures
* No pre­setup of TestSuite/TestCase configuration
* No broad support for ancient Oracle database versions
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