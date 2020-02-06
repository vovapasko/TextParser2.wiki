Please note that the next list of files is important for correct working of the program.
### Files in res/
* credentials.xml - contains all important information for sending data to the server and for sending emails. The changes of this file is uncommitted, so you don't have to worry about always checking your data.
* Dovidnyk_NPP_Irmis.xls - contains all information about providers data from which have to be parsed.
* id.xml - this file is important for filling identification tree in final .xml file. If this file is removed, hardcoded version will be used.
### root directory
* configs.py - contains important settings and locations of important files described above. This file uses Python 3.x pathlib library, which is basically used everywhere in the program. For details refer to https://docs.python.org/3/library/pathlib.html 