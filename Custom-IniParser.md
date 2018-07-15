If you want to use custom IniParser just call Create method on IniWrapperFactory and pass IIniWrapper interface.

If you want to support IDictionary by custom parser make sure that when Read method is called with null key value method returns whole section formatted just like Windows GetPrivateProfileSection method see implementation of [IniParser.cs](https://github.com/Szpi/IniWrapper/blob/master/IniWrapper/IniWrapper/ParserWrapper/IniParser.cs).

For example:
"test=1\0test2=2\0test3=3"