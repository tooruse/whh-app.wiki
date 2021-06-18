# Simply put: A ghetto RAT

Operational Summary:
Written in Go and based around win10 x64, this makes a great reverse TCP shell with some additional features.
Preferably, one would build this on a windows 10 x64 machine/VM so that one would not have to worry about architecture issues when compiling.
In order to change settings, in the main.go files of both the server and the client, change the IP, Port, and other constant variables to desired values.
When desired settings are set, in a command propmt, cd to the server directory and run: go build main.go
Follow the same method for the client.
After that start, the server, load the client onto a victim machine and run.

## RAT Features Walkthrough

Remote access
> * Client tries every 10sec to connect to a specified IP and port.
> * When the server receives a connection, it passes commands and
>   arguments for the client to run as a system command except for
>   specified terms.
> * Specified terms and their arguments are parsed by the server and
>   then passed for the client to run a correlating function

Browser Credentials (Chrome and Firefox)
> * In development...

Keylogging
> * When started, this keylogger outputs key presses to a log
>   file in the directory: %USERPROFILE%\AppData\Local\Packages\Microsoft.Messaging_8wekyb3d8bbwe\
> * Upon restarting the keylogger, a new log file in the same directory will be generated.

Privilege Escalation
> * This function currently utilizes 2 methods of attempting to escalate the current user's privileges.
> * Both methods are still in development...


Persistence
> * This function currently utilizes 2 methods of setting up persistence.
> * Method1 simply copies a file to the current user's Start Menu folder
> * Method2 creates a new registry key in the HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Run
>   registry
