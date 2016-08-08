For many of the instruments provided in b26_toolkit and for others that you may want to use, one uses a DLL provided by the hardware manufacturer and simply loads it using ctypes.WINDLL. However, the DLLs provided occasionally have issues, and this load fails. The two most prominent issues are platform compatibility and DLL language compatibility.

**Platform Compatibility**

If WINDLL throws the error that the DLL is not a valid Win32 application, first check the target platform (specifically, 32 vs 64 bit machines). To do so, call dumpbin.exe (found in the Visual Studio folder) on the DLL. The first header will specify the target as x014C (x86, which is 32 bit) or 0x8664 (x86_64, which is 64 bit), and additional information below will confirm this diagnosis. Opening a python terminal, one can also immediately check the version of anaconda used, as it prints 32 bit or 64 bit automatically in the first line. If these do not match, recompile the DLL to the proper platform if you have the source, or if not contact the company to acquire a new DLL.

**Language Compatibility**

If the two do match, then there is a decent chance the error is caused by the language from which the DLL was created. Python ctypes can only handle DLLs created in C. It will not handle those created in C# or C++, but these are usually compatible with .Net. Thus, attempt to access them using Python for .Net (pip install pythonnet) instead.