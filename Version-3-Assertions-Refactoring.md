**All Version 3 documents should be considered as a DRAFT**

This page lists the current list of changes planned in the assertion areas.

* Changed to stand on there own without references to other packages.
* Does not insert assertion results into database.
* Design that address Security Concerns where functionality may not be available but used by an assertion.
  * Areas of concern DBMS_PIPE & UTL_FILE 
  * Possible plan of action
      * Separate Package that is not installed for those asserts
      * [Conditional Compiler Defines](http://www.oracle.com/technetwork/database/features/plsql/overview/plsql-conditional-compilation-133587.pdf) on the package to disable/enable the functionality.
  
---

[[Version 3 Roadmap|version 3]]
