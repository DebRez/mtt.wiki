Python-Future is a compatibility layer between Python 2.6+ and Python 3.3+. Code written in python 2.6+ can be futurized to make it compatible with python 3.3+.  Code written in python 3.3+ can be pasteurized to make it compatible with python 2.6+. Reasons for using python-future are described in this [FAQ](python-future.org/faq.html).

Combining python virtual environments with code produced using Python-Future will help resolve compatibility issues. 

To convert Python 2.6+ code to Python 2/3 code you need to enter the appropriate python virtual environment, as described in [How to Set up Python Virtual Environments](https://github.com/DebRez/mtt/wiki/How-to-Set-up-Python-Virtual-Environments).  

According to [python-future.org](python-future.org/automatic_conversion.html) for complex projects it is best to divide the porting into two stages.  Stage 1 is for "safe" changes that modernize the code but do not break Python 2.6 compatibility or introduce a dependency on the future package.  Stage 2 is to complete the process.

NOTE: Still figuring out exactly how we want to do this,  the following are the basic directions for converting a python 2.6+ file to a python 2/3 compatible file.

###Stage 1: safe fixes
Run the first stage of the conversion process as follows:
    
    futurize --stage1 mypackage/*.py

With luck, this will not introduce any bugs into the code.  Run a test to see if the file still runs on python 2.6+ before proceeding to the next step. Run the second stage of the conversion process with:

    futurize --stage2 mypackage/*.py

This stage adds a dependency on the future package. Test to see if the new code runs on Python 2.6+ and Python 3.3+.

