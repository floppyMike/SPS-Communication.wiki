# Basic usage
To use the program you must fill out these command-line parameters.
```
./SPS_Com SPS_IP SPS_Port Host
```
* SPS_IP: The host name or ip of the SPS.
* SPS_Port: The port on which the connection to the SPS sits.
* Host: The host-name or IPv4 address of the ProjectSpyder server.

# Configuring the variables.
Variable are configured using the interpret.txt file. <br>
**interpret.txt must adhere to the unix EOL**
## Syntax of interpret.txt
Here is the general layout of the file:
```
#constant
varname1:VARTYPE1
varname2:VARTYPE2

#mutable
varname3:VARTYPE3
varname4:VARTYPE4
```
### Sections
``#`` indicates the start of a section. It uses either ``constant`` or ``mutable``. Each section must end with a newline. <br>
``constant`` means the variables cannot be modified by the server. Only the SPS can modify such variables. <br>
``mutable`` means the variables can be modified by the server. However they will always overwrite the previous values of the SPS.
### Variables
Each ``varname`` can be changed based on the user. <br>
Each ``VARTYPE`` must be of one of these available variable types:
```
BIT      ; Can be either 0 or 1.
BYTE     ; Contains a value between 0 and 255.
WORD     ; Contains a value between 0 and 65535.
DWORD    ; Contains a value between 0 and 4294967295.
CHAR     ; Contains a value between -128 and 127.
INT      ; Contains a value between -32768 and 32767.
DINT     ; Contains a value between -2147483648 and 2147483647.
REAL     ; Contains a value between -3.4E38 and 3.4E38 (7 digits).
```