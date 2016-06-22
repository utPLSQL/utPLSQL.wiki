* Look at the [Issues](https://github.com/utPLSQL/utPLSQL/issues) tagged as for the next release and decide next version number

* Set new version number in the following:
    * `utplsql\source\ut_plsql.pkb` (variable name: `g_version`)

* Update release notes and version number:
    * [`utplsql\documentation\src\release.html`](https://github.com/utPLSQL/utPLSQL/blob/master/documentation/src/release.html)

* Check the copyright years in:
    * [`utplsql\README.md`](https://github.com/utPLSQL/utPLSQL/blob/master/README.md)
    * [`utplsql\documentation\src\copyright_years.txt`](https://github.com/utPLSQL/utPLSQL/blob/master/documentation/src/copyright_years.txt)


## The following was the way it was with SF.NET Need to update everything below this to GitHub Steps.
* Tag the release in SVN

* In the [Bugs Tracker Admin](https://sourceforge.net/p/utplsql/admin/bugs/fields): 
    * Rename the `[next]` milestone to the new version number
    * Set the due date to today(format is mm/dd/yyyy)
    * Tick the Complete box
    * Add a new milestone called `[next]` just below `[none]`
    * Hit `Save`
    * Modify the “Seen in version” field to insert the new version number immediately after the asterisk at the start of the string
    * Hit `Save`

* In the [Feature Requests Tracker Admin](https://sourceforge.net/p/utplsql/admin/feature-requests/fields):
    * Change the `[next]` milestone to the new version number
    * Set the due date to today(format is mm/dd/yyyy)
    * Tick the Complete box
    * Add a new milestone called `[next]` just below `[none]`
    * Hit `Save`

* In the [Support Tracker Admin](https://sourceforge.net/p/utplsql/admin/support-tickets/fields):
    * Modify the “Version” field to insert the new version number immediately after the asterisk at the start of the string
    * Hit `Save`

* Run `utplsql\documentation\src\build_docs.pl`

* Run `utplsql\build\build.pl` and choose option 2 to create and upload the release

* Find the new zip file on the the [Files page](https://sourceforge.net/projects/utplsql/files) and from the Info box, select the checkboxes to make it the default download for all OS’s
