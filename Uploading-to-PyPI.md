To upload a new version to the PyPI repository, use the following cmd commands.

1. Download twine:
    * pip install twine

2. Build the distribution:
    * python setup.py sdist bdist_wheel 

3. Register Package (first time only):
    * twine register dist/<PylabControl or b26_toolkit whl>

4. Set the home directory ($HOME) to the root of the project, so that twine can find $HOME/.pypirc. On windows, instead set the equivalent USERPROFILE environment variable:
    * USERPROFILE=\<filepath>
    
    Confirm that you have done this correctly using:
    * echo %USERPROFILE%

5. Upload the project with twine:
    * twine upload dist/\<PylabControl or b26_toolkit whl> [-r pypitest]
         * hint: use [-r pypitest] argument only if uploading to temporary pip otherwise "real" pip
         * hint: pypitest need to be specified in the $HOME/.pypirc file