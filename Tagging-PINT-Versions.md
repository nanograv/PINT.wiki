The current version string is stored in `pint/_version.py` and is available as `pint.__version__` 

PINT uses MAJOR.MINOR.PATCH versioning inspired by, but not strictly following, [Semantic Versioning](http://semver.org).

To create a new tagged version of PINT (assuming you are going from  0.5.0 to 0.5.1):
* First make sure you are on the PINT master branch in the nanograv/PINT repository and your working copy is clean (`git status`)
* Update `pint/_version.py` to the `string __version__ = '0.5.1' `
* Update CHANGELOG describing the changes since the last version
* Commit that version
* `git push origin`
* Check that travis-ci says that the build is OK, before tagging!  If needed, push any bug fixes.
* `git tag -a 0.5.1 -m "PINT version 0.5.1"` (**always use annotated tags by specifying -a**)
* `git push origin --tags`

Note also that `pint.__commit__` contains the git commit hash of the installed version (this is updated when setup.py is run).