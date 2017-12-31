## Initial Preparation

To compile a build, you must first extract the affiliated platform directory contents in tools. For example, to compile the Windows build, locate _tools/win-sdk_, and open the archive located inside. The archive will contain a _win-sdk_ folder. Extract the contents of the archive's _win-sdk_ folder to _tools/win-sdk_. You should now be able to compile Windows builds.

Repeat the process for other platforms. 

## Compile

Run _engine/build.bat_. By default this will attempt to compile all available platforms. To compile a single platform, open _engine/build.bat_ and modify `bash.exe version.sh all`, replacing `all` with the platform ID of your choice. 

| Platform | ID | 
| ------------- |:-------------:| 
| All Platforms | All |
| Darwin | 10 |
| Linux | 4 | 
| Opendingux | 8 | 
| PSP | 1 | 
| Vita | 2 | 
| WII | 7 |
| Windows | 5 |

Completed binaries will be placed in _engine/releases_ folder.
