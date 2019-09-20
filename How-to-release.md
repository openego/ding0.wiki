## Prerequisites

- make sure the right version is set in setup.py
- Make sure "What's new" file was updated and included in Docs
- Check docs
    1. Build docs locally
       `sphinx-build -b html path/to/doc/ output/path/`
    2. Remove errors and warnings as far as possible

## Release

1. Create pull request (to `master`)
2. Merge or let someone else merge it
2. Check the rendering of the README file  on the master `python setup.py check -r -s`
3. Create a [release tag](https://github.com/openego/ding0/releases) on `master`
4. Release via [PyPI](https://pypi.python.org/pypi/ding0) (if you don't have permissions for this repo, ask @gplssm, @nesnoj) This [link](https://packaging.python.org/tutorials/packaging-projects/#generating-distribution-archives) may be helpful.
   1. Pull master to get the release tag (If you do not see the tag type 'git fetch'.)
   2. Make sure you have the latest versions of setuptools and wheel installed:

      `python3 -m pip install --user --upgrade setuptools wheel twine`

   3. Now run this command from the same directory where setup.py is located:

      `python3 setup.py sdist bdist_wheel`

   4. README - Last check on README file because it will be the first page on PyPi

      `python3 -m twine check dist/*`
      
      If errors occur fix them now and check again. It is NOT possible to fix them after the release.

   5. Run Twine to upload all of the archives under dist to TestPyPI (you need to [register at TestPyPI](https://test.pypi.org/account/register/) first)

      `(python3 -m) twine upload --repository-url https://test.pypi.org/legacy/ dist/*`

   6. Before uploading to PyPI you can now test the uploaded package by installing it from TestPyPI and check if everything works correctly (e.g. run an example).

      `python3 -m pip install --index-url https://test.pypi.org/simple/ --no-deps example-pkg-your-username`

   7. If everything works as expected you can now upload the new windpowerlib version to PyPI.

      `twine upload dist/*`

   2. The upload requires a `~/.pypirc` file with your PyPI credentials.
   3. Make sure you are in `master` branch.
   4. Use `python3 setup.py register sdist upload` to register and upload package to PyPI.
5. List package versions in [[Installed-packages]] by using `conda list --export`


## After release

- bump version to the next one (in dev branch) specified in `setup.py`
- Add "What's new" file for next version: file itself and include statement in `whatsnews.rst`
- [[Generate a new dataset]]
- Add Zenodo badges to GitHub: source code and data
