Making a new release of MDPOW:

We make releases from develop (master is retired, eventually we'll rename develop into main):

# Deployment to PyPi
Deployment is automated via GHA. GitHub is registered as trusted in PyP and testPyPi.

1. make sure that all issues for the mile stone have been addressed
2. finalize **CHANGES**
   - release date
   - check completeness
4. commit changes to develop and wait for CI to pass
6. Tag the release 
   ```
   git tag -m "Release X.Y.Z" release-x.y.z
   git push --tags
   ```
   The tag will automatically trigger the TestPyPi deployment action and the release will show up in https://test.pypi.org/project/MDPOW/.
7. [Test the release](https://packaging.python.org/en/latest/guides/using-testpypi/#using-testpypi-with-pip) 
   ```
   mamba create -n mdpowtest python=3.12 pytest gromacs cairosvg
   mamba activate mdpowtest
   pip install pybol
   pip install --index-url https://test.pypi.org/simple/ --extra-index-url https://pypi.org/simple/ MDPOW
   pytest --pyargs mdpow
   ```
8. [Create a release on GitHub](https://github.com/Becksteinlab/MDPOW/releases) from the tagged commit. Add notes, i.e., a condensed summary of `CHANGES` and typically a link to the `CHANGES` of the tagged release. Push as an announcement.


# Finalize

12. Close milestone on GitHub
13. On develop, bump release in `version.py` and add next entry to `CHANGES`.
