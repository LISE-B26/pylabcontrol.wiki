To upload a new version to the PyPI repository, use the following cmd commands.

1. Download twine:
    * pip install twine

2. Build the distribution:
    * python setup.py sdist bdist_wheel 
    * hint: move to directory that contains setup.py (e.g. C:\Users\Experiment\PycharmProjects\PyLabControl)

3. Register Package (first time only):
    * twine register dist/<PylabControl or b26_toolkit whl>

4. Set the home directory ($HOME) to the root of the project, so that twine can find $HOME/.pypirc. On windows, instead set the equivalent USERPROFILE environment variable:
    * SET USERPROFILE=\<filepath> (e.g. SET USERPROFILE=C:\Users\Experiment\PycharmProjects\PyLabControl)
    
    Confirm that you have done this correctly using:
    * echo %USERPROFILE%

5. Upload the project with twine:
    * twine upload dist/\<PylabControl or b26_toolkit whl> \[-r pypitest] (e.g. twine upload dist/PylabControl-0.1.7-py2-none-any.whl -r pypitest)
         * protip: version number has to be unique every time you upload. This is set manually in setup.py
         * hint: use -r pypitest argument only if uploading to temporary pip otherwise "real" pip
         * hint: pypitest needs to be specified in the $HOME/.pypirc file


6. Install
    * pip install PyLabControl (or pip install -i https://testpypi.python.org/pypi PyLabControl for temporary pip)
          * protip: make sure that you have the right Python version (Python 2.7) otherwise you might get an error "Could not find a version that satisfies the requirement PyLabControl ..."