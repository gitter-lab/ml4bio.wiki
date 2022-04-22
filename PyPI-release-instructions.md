This wiki contains brief notes on how to update the PyPI [`ml4bio` package](https://pypi.org/project/ml4bio/).
It follows the [Python packaging guide](https://packaging.python.org/tutorials/packaging-projects/#generating-distribution-archives) step-by-step with some additional GitHub-related steps.
It assumes accounts already exist on the [Test PyPI](https://test.pypi.org/) and [PyPI](https://pypi.org/) sites.

All commands are executed with the `ml4bio` conda environment from the root of the `ml4bio` repository.
First, test the current version of the code carefully to make sure it is ready for release.
This is especially important because we do not have unit tests for the graphical interface.
Uninstall any previously installed versions of the package and reinstall from source.
```
pip uninstall ml4bio
pip install -e .
```

Update the version number in `__init__.py` based on whether the new release has major or minor changes.
Commit and push the update to GitHub.

Update important Python packages and generate files for the new release.
This must be executed after bumping the version number above.
```
pip install --upgrade setuptools twine wheel
python setup.py sdist bdist_wheel
```

Upload the new version of the package to Test PyPI.
Then install the uploaded version and confirm it works.
```
twine upload --repository-url https://test.pypi.org/legacy/ dist/*
pip uninstall ml4bio
pip install -i https://test.pypi.org/simple/ ml4bio
```

Upload the package to PyPI.
Then install the uploaded version and confirm it works.
```
twine upload dist/*
pip uninstall ml4bio
pip install ml4bio
```

It may take 5-10 minutes for the latest version to be available on PyPI.
Git Bash has a [known issue](https://github.com/git-for-windows/build-extra/blob/master/ReleaseNotes.md#known-issues) with MinTTY that causes the `twine` command to [hang](https://github.com/pypa/packaging-problems/issues/197).
Add `winpty` before the `twine` commands as a workaround.

Finally, tag the git commit and push a new release to GitHub.
For example, for version `0.1.1` execute.
```
git tag -a v0.1.1 -m "Version 0.1.1"
git push origin v0.1.1
```

Visit <https://github.com/gitter-lab/ml4bio/releases> and draft a new release for the new tag.
Manually add release notes describing the changes since the last release.
Review the [commits since the last release](https://github.com/gitter-lab/ml4bio/compare/v0.1.1...master) and pull requests referenced by those commits to help prepare release notes.

After making the release, visit the [Zenodo archive](https://doi.org/10.5281/zenodo.6478104).
Update the contributor list, software license, reference, and any other metadata.

New maintainers can be added to the `ml4bio` package on PyPI.
They can then upload new releases.
To do this, the owner (`agitter`) would visit <https://pypi.org/manage/project/ml4bio/collaboration/> and add the new maintainer's PyPI username.