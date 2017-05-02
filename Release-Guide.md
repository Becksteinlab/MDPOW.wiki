Making a new release of MDPOW:

# On develop
1. make sure that all issues for the mile stone have been addressed
2. finalize **CHANGES**
   - release date
   - check completeness
3. set `RELEASE = True` in `mdpow/version.py`
4. commit changes to develop and wait for Travis CI to pass

# On master
5. merge develop into master
   ```
   git checkout master
   git merge develop
   ```
6. Tag the release on master
   ```
   git tag -m "Release X.Y.Z" release-x.y.z
   ```
7. Push master
   ```
   git push
   git push --tags
   ```
8. [Create a release on GitHub](https://github.com/Becksteinlab/MDPOW/releases) from the tagged commit. Add notes, i.e., a condensed summary of `CHANGES` and typically a link to the `CHANGES` of the tagged release.

# PyPi
For background see the [Python Packaging User Guide : Uploading your project to PyPi](https://packaging.python.org/distributing/#uploading-your-project-to-pypi). Interaction with PyPi is handled by [twine](https://pypi.python.org/pypi/twine) (which needs to be installed).

9. Create [distribution packages](https://packaging.python.org/distributing/#packaging-your-project)
   ```
   python setup.py build sdist bdist_wheel
   ```
10. Optional: create detached signatures to [sign the packages](https://packaging.python.org/distributing/#upload-your-distributions):
    ```
    ls dist/MDPOW-*.{tar.gz,whl} | xargs -I% gpg --detach-sign -a %
    ```
11. Upload distribution to PyPi
    ```
    twine upload dist/*
    ```

# Finalize

12. Close milestone on GitHub
13. On develop, bump release in `version.py` and add next entry to `CHANGES`.
