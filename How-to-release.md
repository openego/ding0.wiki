## Prerequisites

- make sure the right version is set in setup.py
- Make sure "What's new" file was updated and included in Docs
- Update API docs with sphinx-apidoc

## Release

1. Create pull request (to `master`)
2. Merge or let someone else merge it
3. Create a [release tag](https://github.com/openego/ding0/releases) on `master`
4. Release via [PyPI](https://pypi.python.org/pypi/ding0) (if you don't have permissions for this repo, ask @gplssm, @nesnoj)
   1. Pull master to get the release tag
   2. The upload requires a `~/.pypirc` file with your PyPI credentials.
   3. Make sure you are in `master` branch.
   4. Use `python3 setup.py register sdist upload` to register and upload package to PyPI.
5. List package versions in [[Installed-packages]] by using `conda list --export`


## After release

- bump version to the next one (in dev branch) specified in `setup.py`
- Add "What's new" file for next version: file itself and include statement in `whatsnews.rst`
- [[Generate a new dataset]]
- Add Zenodo badges to GitHub: source code and data
