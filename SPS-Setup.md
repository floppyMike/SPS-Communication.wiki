# Adding the Variables
Think about which variables you need for the communication between Server and SPS, for which direction they are used and what types they have. Write these variables into the [interpret.txt file](https://github.com/floppyMike/SPS-Communication/wiki/Usage#syntax-of-interprettxt). 
e.g. 
```
#constant
cbit:BOOL
cbit2:BOOL
cbyte:BYTE
cword:WORD
cdword:DWORD
cchar:CHAR
cint:INT
cdint:DINT
creal:REAL

#mutable
mbit:BOOL
mbit2:BOOL
mbyte:BYTE
mword:WORD
mdword:DWORD
mchar:CHAR
mint:INT
mdint:DINT
mreal:REAL
```

# Adding the DB's
Add two GlobalDB's to your SPS, one for the constant variables and one for the mutable variables.  
If you use a S7 1200 or S7 1500 SPS, make sure that the `optimized block access` is deactivated in the settings of the DB's.
![Screenshot of the settings of an example db in the TIA portal](https://github.com/floppyMike/SPS-Communication/blob/master/files-for-the-wiki/db-settings.png)  
Add the variables from the interpret.txt file to the DB's. They must have the same order as in the interpret.txt file. In addition, you must take into account special features regarding the size and address of the variables.

## Variable representation in the SPS
This interface can only read bytes at a specific location from the SPS. It can't figure out what the size or position of a specific variable in the memory is. To solve this problem, the variables are specified in the interpret.txt file. The interface calculates the size of a variable from its type and the position of the variable from the types of the previous ones.  
But the variables in the SPS are not always located directly one after the other in the memory. 
There are several rules for it.  
The TIA-Portal automatically complies with these rules. **But if you change the type of a variable or add a new variable in between two already existing variables, it may result in longer spaces between the variables. This may cause errors while reading and writing, because this interface always acts like the variables were written after another, without not necessary spaces between them.**  
![Screenshot of an example db in the TIA portal for the interpret.txt file shown above ](https://github.com/floppyMike/SPS-Communication/blob/master/files-for-the-wiki/TIA-Portal%20DB%20example.PNG)  
The variables in this example are located right.  

### Rules for the location of the variables
* Up to 8 `BOOL` variables are stored in one byte.
* 1 byte variables (`BYTE` and `CHAR`) are stored in one byte. The Memory Address is an integer (odd or even).
* 2 or more byte variables have a Memory Address that is always even. If the next free address is odd, it is omitted. (like the address 9, between the `CHAR` and the `INT` in the picture above).  

# Settings for the SPS (S7 1200 and S7 1500 only)
If you use a S7 1200 or S7 1500 SPS, make sure that the Protection of the SPS is set to `full access` in the SPS-settings and that `Permit access with PUT/GET communication from remote partner` is checked.
![Screenshot of the settings of an example db in the TIA portal](https://github.com/floppyMike/SPS-Communication/blob/master/files-for-the-wiki/plc-settings.png)  

# Starting the Interface
You need to provide the Port and the Host of the SPS as [command-line parameters](https://github.com/floppyMike/SPS-Communication/wiki/Usage#basic-usage)  
The Port is usually `102` because ISO-on-TCP is used. ([More Information on the Siemens website](https://support.industry.siemens.com/cs/document/8970169/which-ports-are-used-by-the-various-services-for-data-transfer-via-tcp-and-udp-and-what-should-you-watch-out-for-when-using-routers-and-firewalls-?dti=0&lc=en-WW))  
The interface should work now. If not you can look at the [known issues](https://github.com/floppyMike/SPS-Communication/wiki/Known-Issues) page.
