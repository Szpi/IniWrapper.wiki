- By default IniWrapper check if ini file exists and if it doesn't library creates it with default values of given configuration class.
- Library by default replace null values to empty string while saving
- For null complex data type library creates instance of it and save it's default values and apply above rules

**Note: In next release Settings will be introduced to configure behavior of library**