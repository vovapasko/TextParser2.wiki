Welcome to the TextParser2 wiki!

Globally the work of this program is divided on 3 stages:
1. Extracting data from outer source. In our case it is given .xls file (https://github.com/vovapasko/TextParser2/blob/master/res/Dovidnyk_NPP_Irmis.xls). Also at this stage should be generated filenames of external .xlm providers' files the data from which should be extracted further.
2. Parsing data from external .xml files (described above) and handling them according to the task. As a output data on this stage we should have Python dict which is ready for writing to final .xml file. 
3. Writing handled data to final .xml file.

The entry point of the program is in [main.py](https://github.com/vovapasko/TextParser2/blob/master/main.py)

According to the task there are also some additional logical parts of the program: 
* A module to write data to the sftp server
* A module to send email about excess of the value form provider if emergency mode is turned off
* Bash script for simpler running venv and program