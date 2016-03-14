These are the results from a fresh install of the "utplsql-2-3-0.zip" file.

### ER Diagram

**_IMAGE MISSING_**

There are 24 database tables created during the utPLSQL installation.  This E-R Diagram was created from an SQL Developer Data Modeler Data Dictionary Import of those tables.

### Tables UT_ASSERTION Table

**_IMAGE MISSING_**

The UT_ASSERTION table is pre-loaded with data when utPLSQL is installed in the database.  There are 16 more columns in this table, but they all have the same data values.

### UT_CONFIG Table

**_IMAGE MISSING_**

This UT_CONFIG record is created when the "utconfig.autocompile" procedure is run.

### UT_PACKAGE Table

**_IMAGE MISSING_**

After the "BETWNSTR" unit test example is run, only 4 tables are populated with data. This UT_PACKAGE record is created the first time the "utPLSQL.test ('betwnstr')" procedure is run.

### UT_UTP Table

**_IMAGE MISSING_**

This UT_UTP record is created the first time the "utPLSQL.test ('betwnstr')" procedure is run.  It records a subset of data already recorded in the UT_PACKAGE table.

### UTR_UTP Table

**_IMAGE MISSING_**

This is the UTR_UTP table after 2 runs of the "BETWNSTR" unit test demo.

### UTR_OUTCOME Table

**_IMAGE MISSING_**

This is the UTR_OUTCOME table after 2 runs of the "BETWNSTR" unit test demo.  Of particular interest is the data in the DESCRIPTION field.  Test failures are also recorded the same way.  This column is a truncation of 6 data elements:
* Package Name
* Procedure Name from the Unit Test Package
* Assertion Test Name
* Assertion Test Message
* Expected Results
* Actual Results