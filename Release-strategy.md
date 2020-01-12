zfit follows the major.minor.patch strategy. 1.0 should be considered stable, larger **breaks** should occur in the 'major' version only.

## Release steps:
- update contributers and authors

- adjust changelog
- adjust right documentation link in readme by replacing the versio in 'stable documentation' link with the new version
- update conda-forge recipe if needed
- push a tag with the exact release version only "major.minor.patch" such as "0.5.1". This triggers the CD.
- check if the travis build succeeded (can fail due to statistical unittests). Otherwise, manually restart the build.
- set again 'latest' in documentation link instead of the explicit version