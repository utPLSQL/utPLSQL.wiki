**All Version 3 documents should be considered as a DRAFT**

Currently there is a `ut_plsql` that contains suite management, test execution, and many other things.    `ut_plsql` will now sill be the primary API interface end users and as such will know about most of the other packages in utPLSQL.   But it should not be doing all of the work it needs to be broken up in to multiple packages.

* New Package that Manages Test Suites
  * Stores and retrieves Tests Suites configurations in tables.

**Need to Flush out all the details still**