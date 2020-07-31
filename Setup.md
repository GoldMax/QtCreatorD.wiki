### Compiler settings
1. Tools -> Options... -> Build & Run -> Compilers    
2. Add -> Custom   
3. Name: `DMD`    
4. Compiler path: _full path to dmd_   
5. Make path:  _full path to dmd_   
6. Error parser -> Custom -> Custom Parser Settings ...
    * Error message capture pattern: `(.*)[(](\d+)[)]: (.*)` ( or `(.*)[(](\d+)[)]: Error: (.*)`)       
    * Error message: `src/main.d(8): Error: undefined identifier s`

### Kit settings     
1. Tools -> Options... -> Build & Run -> Kits   
2. Add   
3. Name: `DMD`   
4. Compiler: `DMD`   
5. Qt version: `None`   
6. Make default   

### Disable debugging helpers
1. Tools -> Options... -> Debugger -> Locals & Expressions
2. Uncheck `Use Debugging Helper`

### Disable SIGUSR1 and SIGUSR2
1. Tools -> Options... -> Debugger -> GDB
2. Enter `handle SIGUSR1 pass nostop noprint` and `handle SIGUSR2 pass nostop noprint` in "Debugging Helper Customization"