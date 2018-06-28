## Updating the auto-generated documentation
To recompile the documentation, open up command line (or Terminal), change directory to PyLabControl/docs, and run the command

    >> sphinx-build -b html ./source ./build

## Sphinx in Pycharm
As of now, we do not have a way of getting PyCharm to recompile the sphinx docs.

## Adding or Editing pages in the html docs
The docs are made up of the code API (automatically generated) as well as manually written static pages (in _static/). To make you own page, simple create a new .rst file in _static/, and make sure it is properly referenced in the index.rst file in docs/. (Should be self-explanatory)