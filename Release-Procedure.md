* Look at the [Issues](https://github.com/utPLSQL/utPLSQL/issues) tagged as for the next release and decide next version number

* Set new version number in the following:
    * `utplsql\source\ut_plsql.pkb` (variable name: `g_version`)

* Update release notes and version number:
    * [`utplsql\documentation\src\release.html`](https://github.com/utPLSQL/utPLSQL/blob/master/documentation/src/release.html)

* Check the copyright years in:
    * [`utplsql\README.md`](https://github.com/utPLSQL/utPLSQL/blob/master/README.md)
    * [`utplsql\documentation\src\copyright_years.txt`](https://github.com/utPLSQL/utPLSQL/blob/master/documentation/src/copyright_years.txt)

* Verify everything has been pushed to the master repository.

* Run `utplsql\build\build.pl` and choose option 2 to create and release and update website.

* Visit the release page: https://github.com/utPLSQL/utPLSQL/releases
   *  In steps below replace X-X-X with the new version number.
   *  Press "Draft a new release"
   *  Create Tag: utplsql-X-X-X 
   *  Title: vX.X.X
   *  Write a descriptive note regarding release, this can typically be taken from text used on release.html
   *  Drag and Drop - Release ZIP on to site.
   *  Save as Draft and then preview release to verify it is correct.
   *  Re-edit Release and press Publish Release.

* Make Announcement Blog Post
* Update [downloads.md](https://github.com/utPLSQL/utPLSQL.github.io/blob/master/downloads.md) on website
* Post announcement on utplsql twitter feed.
