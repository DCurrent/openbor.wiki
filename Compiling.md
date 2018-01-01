## Initial Preparation

### Extraction
All platforms require their respective tool archives to be extracted before compiling. The following is a step by step guide using the Windows platform as an example. Unless noted below for specfic platforms, no additional steps are required.

1. Download or clone the OpenBOR git repository into a location of your choice. The repository should contain an _engine_ and _tools_ directory. [[media/openbor-folder-top.PNG]]
1. Open the _tools/win-sdk_ directory. You should find an archive file inside also named _win-sdk_. [[media/openbor-folder-win-sdk.PNG]]
1. Upon opening the _win-sdk_ archive, you will notice it contains a directory named (surprise), _win-sdk_. [[media/openbor-folder-win-sdk-rar.PNG]]
1. Extract the contents of _archive win-sdk_ to _tools/win-sdk_. [[media/openbor-folder-win-sdk-extracted.PNG]]

## Compile

Run _engine/build.bat_. By default this will attempt to compile all available platforms. To compile a single platform, open _engine/build.bat_ and modify `bash.exe build.sh all`, replacing `all` with the platform ID of your choice. 

| Platform | ID | 
| ------------- |:-------------:| 
| All Platforms | All |
| Darwin | 10 |
| Linux | 4 | 
| PSP | 1 | 
| Vita | 2 | 
| WII | 7 |
| Windows | 5 |

Completed binaries will be placed in _engine/releases_ folder.
