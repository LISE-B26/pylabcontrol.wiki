To upload a new version to the PyPI repository, use the following cmd commands.

1. Download twine:
    * pip install twine

2. Delete the contents in the build and dist folders.
    * if this is not done, the old version in the build folder will be uploaded

2. Change the version number in setup.py. The version number must be unique for every upload.

3. Build the distribution:
    * python setup.py sdist bdist_wheel 
    * hint: move to directory that contains setup.py (e.g. C:\Users\Experiment\PycharmProjects\PyLabControl)

4. Register Package (**first time package upload only, not necessary if there is any version of the package on the **):
    * twine register dist/<PylabControl or b26_toolkit whl>

5. (Optional) Set the home directory ($HOME) to the root of the project, so that twine can find $HOME/.pypirc. On windows, instead set the equivalent USERPROFILE environment variable:
    * SET USERPROFILE=\<filepath> (e.g. SET USERPROFILE=C:\Users\Experiment\PycharmProjects\PyLabControl)
    
    Confirm that you have done this correctly using:
    * echo %USERPROFILE%
    
    *If you don't do this, it won't find the .pypirc file. This is in principle fine, and you should be prompted for credentials.

6. Upload the project with twine:
    * twine upload dist/\<PylabControl or b26_toolkit whl> \[-r pypitest] (e.g. twine upload dist/PylabControl-0.1.7-py2-none-any.whl -r pypitest)

         * hint: use -r pypitest argument only if uploading to temporary pip otherwise "real" pip
         * hint: pypitest needs to be specified in the $HOME/.pypirc file


7. Install
    * pip install PyLabControl (or pip install -i https://testpypi.python.org/pypi PyLabControl for temporary pip)
          * protip: make sure that you have the right Python version (Python 2.7) otherwise you might get an error "Could not find a version that satisfies the requirement PyLabControl ..."