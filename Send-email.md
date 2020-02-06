The file of this code is in [MailSender.py](https://github.com/vovapasko/TextParser2/blob/master/tools/MailSender.py) It takes all important data from res/credentials.xml. The main fields initializer uses get_data_from_cred(key, subroot) function from tools.py. **Please note that if there is no value to the key in credentials.xml, so just the value of the key will be returned as a result and you probably will get the connection error.**

The usage of this class is the following: 
```python
mailSender = MailSender()
mailSender.set_subject(configs.mail_subject)
content = handle_mail_content(one_interval_bad_values, whole_interval_bad_values)
mailSender.set_content(content)
mailSender.set_attachment([configs.logs_dir / logfilename])
mailSender.send_message()
``` 
To activate sending email set the appropriate flag in main function to `True`
```python
start(par_datetime=custom_datetime, write_to_server=False, send_mail=True, emergency_mode=False)
```
**Please note that for now, this class can send emails only from gmail domain. The recipient can have any domain**
**Mail is sent only if there are values that are more than boundary values.**