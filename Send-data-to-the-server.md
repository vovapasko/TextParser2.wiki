The file of this code is in [ServerWriter.py](https://github.com/vovapasko/TextParser2/blob/master/tools/ServerWriter.py)
It takes all important data from [res/credentials.xml](https://github.com/vovapasko/TextParser2/blob/master/res/credentials.xml). The main fields initializer uses `get_data_from_cred(key, subroot)` function from [tools.py](https://github.com/vovapasko/TextParser2/blob/b943aa4280b01ef7599f46b32779ddb66df06628/tools/tools.py#L42)
**Please note that if there is no value to the key in credentials.xml, so just the value of the key will be returned as a result and you probably will get the connection error**

```python
writer = ServerWriter()
writer.write_to_sftp(filename)
```

To activate sending data to the server set the appropriate flag in main function to `True`
```python
start(par_datetime=custom_datetime, write_to_server=True, send_mail=False, emergency_mode=False)
```