zfit follows the major.minor.patch strategy. 1.0 should be considered stable, larger **breaks** should occur in the 'major' version only.

## Release steps:
- update contributers and authors
- adjust changelog titles
- check that docs build in readthedocs or local
- create a new github release with a tag of the exact release version, i.e. "major.minor.patch" such as "0.5.1". This triggers the CD.
- check if the Github Action build succeeded and the cd sucessfully runs the deploy stage
- update conda-forge recipe if needed
- (spack update)
