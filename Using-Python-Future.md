Python-Future is a compatibility layer between Python 2.6+ and Python 3.3+. Code written in python 2.6+ can be "futurized" to make it compatible with python 3.3+.  Code written in python 3.3+ can be "pasteurized" to make it compatible with python 2.6+. Reasons for using python-future are described here: [python-future.org/faq.html](python-future.org/faq.html).

Combining python virtual environments with code produced using Python-Future will help resolve compatibility issues. 

To convert Python 2.6+ code to Python 2/3 code you need to set up the appropriate python virtual environment, as described in [How to Set up Python Virtual Environments](https://github.com/DebRez/mtt/wiki/How-to-Set-up-Python-Virtual-Environments).  Use the pyenv.txt provided with MTT as your resource (-r) file. The version of Python you use for the conversion does not matter. (NEED TO CONFIRM THIS)

##### Conversion to Python 2/3 compatible code

Scripts written in Python 2 (2.6+) will need to be updated as follows:

    $ futurize -0 -w filename.py

Scripts written in Python 3 will need to be updated like this:

    $ pasturize -0 -w filename.py

##### Test Your Code

Confirm that the file was not broken by the conversion.  At the minimum set up your system to test the file using Python 2.6, 2.7, 3.3, and 3.4+.  This can be done easily using virtual environments.