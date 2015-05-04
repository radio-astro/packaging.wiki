# Release procedure

This describes the procedure for making a new release of your software.

* First check if all issues are solved for this release. If not fix or assign them to next release.
* Update version numbers in source. Probably  in `CMakeLists.txt` in the root for C(++) program or `<package>/__init__.py` for python library.
* Update `CHANGES` file in project root with a small summary of the most important changes in this release. Optionally with issues ID. Good idea to keep discussions related to the issue on the issue page.
* If everything is OK, draft a new release: `https://github.com/<org>/<software>/releases/new`
* github convention is to use the format v2.0.0
* Download the tarball, make sure that everything works properly.
* Announce the release! Let people know we have a new release.

# How to make a package

how to create a package and upload it to the PPA: [[Packaging|Packaging]].

# how to update an existing package

how to update an existing package with a watch file: [[Update|Update]].