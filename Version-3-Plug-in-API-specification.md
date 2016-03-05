**All Version 3 documents should be considered as a DRAFT**

## Version 3 Plug-in API specification

A package can contain one or more plug-ins.   Plug-ins provide hooks to interact and report on various systems in utPLSQL.

The following areas are envisioned to have a plug-in architecture.

*  Assertion result storage, where a different package can be to supply assertion results.
*  Test Execution, hooking the process before, and after `setup`, `test` and `teardown` procedures.
*  Suite Execution, hooking starting and ending of a `test suite`
*  Suite Storage, allowing for custom storage of Suite calls.

The following plug-ins are currently envisioned to be part of the default product:

* DMBS_OUTPUT Test Reporter for both tests and Suites
* DB Table Reporter for both tests and Suites
* Secondary Assertion storage for internal tests (To allow testing utPLSQL in utPLSQL)
* Suite Storage to Tables
* Suite Storage in Memory  (Only may be needed for self testing and may not be needed at all)
* Test Execution Profiling and Coverage Analysis


### Plug-in Metadata functions

* A plug-in package will provide one or more metadata functions that describe the plugin to the utPLSQL system.
* A plug-in will provide a friendly name so it can be referenced and used easily.

### Plug-in Manager

* Will be responsible for managing the registration of plug-ins.    
* Will be responsible for managing which plug-ins are "enabled by default"
* When an area of functionality that allows for plug-ins is executed it can optionally specify a set of plug-ins to use
* When an area of functionality that allows for plug-ins is executed if it does not specify a set of plug-ins to use it will use the default plugins

---

[[Version 3 Roadmap|version 3]]
