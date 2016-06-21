##Using Python Virtual Environments Managed With virtualenv

The standard python virtual environment settings are in mtt/pyenv.txt as described in the mtt/console/README.md file. To see which virtual environments have been setup type:

    $ workon

To switch between environments type:

    $ workon yourEnv

To exit a virtual environment type:

    $ deactivate

It is important to exit the current virtual environment before making a new virtual environment.

    $ deactivate
    $ mkvirtualenv -r yourEnv.txt yourEnv

In order to make the conversion between code already written in Python 2.6+ to Python 2/3, or to make Python 3+ code work with Python 2/3 use the environment text file pyenv2_3.txt to setup your working environment. This contains the future python module.

###Converting Python 2.6+ files to Python 2/3 compatible files



