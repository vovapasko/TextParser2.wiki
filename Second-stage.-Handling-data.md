* For this stage is responsible all code in the package [files_parser](https://github.com/vovapasko/TextParser2/tree/master/files_parser). 
* The main function for all this stage is [parse(...)](https://github.com/vovapasko/TextParser2/blob/2a14fe56b524c592679c964e94424dd9f459c34d/files_parser/global_parser.py#L100) 
**Please note that this function works for each provider separately!** It means that if you have a list of providers `filenames = [a, b, c, d]`, please use this function for every provider like it is shown [here](https://github.com/vovapasko/TextParser2/blob/2a14fe56b524c592679c964e94424dd9f459c34d/main.py#L44)
`tmp = parse(configs.path_to_files, filenames[provider_key], value, provider_key, emergency_mode)`

