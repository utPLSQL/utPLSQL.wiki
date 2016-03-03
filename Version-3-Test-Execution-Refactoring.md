**All Version 3 documents should be considered as a DRAFT**

This page lists the current list of changes planned in the Test Execution areas.

* New package that handles execution of a single test.
  * Does not touch database - Driven by pl/sql record and collection types.
  * Does not care what the setup,teardown, or execute procedures are
  * Checks to makes sure setup, teardown, or execute procedures  exist if specified.
  * Will fail by adding an assertion entry if owner,package or execute procedure is not specified.
  * Will fail by adding an assertion entry if package is invalid
  * Plugin Architecture for alternative package to query for assertion results.  Used in unit testing utPLSQL.
  * Plugin Architecture to allow hooks before and after calls to setup, teardown, and execute procedures.  This is so that the SQL-Profiler can be hooked.
  * Reports Assertion results as a record.   Assertions don't care if they are being run under test, so test execution is responsible for collecting results from Assertions and returning them.

* New Package executes a Test Suite
  * Does not touch database - Driven by pl/sql record and collection types.  
  * Adds Reporting Plugin Architecture


---

[[Version 3 Roadmap|version 3]]
