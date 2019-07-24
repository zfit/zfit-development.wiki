zfit follows the major.minor.patch strategy. 1.0 should be considered stable, larger **breaks** should occur in the 'major' version only.

## Release steps:
- update the `__version__` in `zfit.__init__` **and** in the setup.py to the release version
- update contributers and authors
- update setup.py metadata

- push a tag with the exact release version only "major.minor.patch" such as "0.5.1". This triggers the CD.

- check if the travis build succeeded (can fail due to unittests). Otherwise, restart the build.
