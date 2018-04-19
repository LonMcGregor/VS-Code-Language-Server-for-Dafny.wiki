# Dafny
Dafny has a server `DafnyServer.exe`. This is a long-running server that receives requests.

Requests include a verb, like `verify`, a text document (base64ed).

Operates using a standard stream written to and read from.

# VS Code
## Server
Has an underlying server that acts as an intermediary between the client and the DafnyServer.
I think some people might just implement their language server here, but for our purpose we need to communicate with a separate executable.
Some of the language stuff, like code actions, are handled here.

Needs to communicate with DafnyServer. Also needs to communicate with client.
* Communication to client done using `vscode.notification` system.
* Communication to DafnyServer done using standard i/o on the `DafnyServer.exe` process

## Client
This is the actual extension that is shown to the user.
Only communicates to the server component using the `vscode.notification` system.
