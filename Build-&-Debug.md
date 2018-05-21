Instructions adapted from 
* https://github.com/Microsoft/dafny/wiki/INSTALL
* https://github.com/LonMcGregor/VS-Code-Language-Server-for-Dafny/README.md

# Branch
Tactics are being developed on the tactics branch. Make sure to switch branch if needed.

# Prerequisites
Visual Studio 2017 - https://www.visualstudio.com/
* Visual Studio should be set up for .NET development
* Include the Visual Studio Extension development SDK
Code Contracts - https://marketplace.visualstudio.com/items?itemName=RiSEResearchinSoftwareEngineering.CodeContractsforNET
Visual Studio Code - https://code.visualstudio.com/
Node.js & NPM - https://nodejs.org/en/

# Repository Setup
Clone the following directories:
* https://github.com/boogie-org/boogie
* https://github.com/boogie-org/boogie-partners
* copy Coco.exe to \boogiepartners\CocoRdownload
* https://github.com/ggrov/dafny
* https://github.com/LonMcGregor/VS-Code-Language-Server-for-Dafny

# Building
## Dafny & Visual Studio Extension
Third, build the following projects in the following order:
* boogie\Source\Boogie.sln
* dafny\Source\Dafny.sln
* dafny\Source\DafnyExtension.sln
Note: Due to a dependency issue in ggrov/dafny, you may need to build the Dafny.sln twice to make sure it is completely built.

## VS Code Extension
### Server
* Open VS Code and use File > Open Folder > And select the "server" folder
* In the integrated terminal (View > Integrated Terminal), type npm install
* Tasks > Run Build Task
### Client
* File > New Window
* In the new VS Code window use File > Open Folder > And select the "client" folder
* In the integrated terminal (View > Integrated Terminal), type npm install
* Debug > Start Debugging
* It will prompt you to download dafny
* Close the experimental instance when this completes
* In the client, find the dafny folder
* Copy this to something like dafny_default
* Find the file client/updateDafnyBuild.sh
* Set the appropriate paths in this file and run it from within the client directory (this is a bash script)
* Alternatively, find the Dafny build directory and copy the binaries you have built in the eariler step (i.e. the ones that have tactics support)

# Debugging
## DafnyServer Executable
* Once the client is debugging, open Visual Studio 2017 to the dafny solution
* Go to Debug > attach to process
* Select the dafnyserver.exe process

### Useful Tips
* If this is not listed yet, open a .dfy file to start the dafny server for verifying
* If it crashes, make sure the VS Code extension restarted dafnyserver, then use Debug > Re-attach
* If it crashes, check the output view in visual studio for the exception type. Then use the Exception settings dialog to enable breaking on exception thrown for that specific exception.Otherwise, VS may just stop debugging when the dafnyserver exe quits unexpectedly.

## VS Code Language Server
* In the server VS Code instance, go to debugging side panel
* Press the Start Debugging Button ▶
	
