# File Handling
System verlilog allows us to read and write files in the system or disk.
We will have different file operations in system verilog
1.fopen()
2.fclose()
3.read and write file operations
4.Read and append 
## fopen()
A file can be opened for either read or write using the $fopen() system task.This task will return a datatype handle called a file descriptor. This handle should be used to read and write into that file until it is closed.  

**syntax**  

`datatype filehandle`  
`filehandle = fopen("filename","r")`

## fclose()
The file descriptor(handle) is closed is using fclose.  
**syntax**   
`fclose(filehandle)`

Types of file operations  
We will have read ,write and append modes in the file operations.  

|Argument | Description|
-- | --
"r" | Open for reading
"w" | Create for writing, overwrite if it exists
"a" | Create if file does not exist, else append; open for writing at end of file
"r+" | Open for update (reading and writing)
"w+" | Truncate or create for update
"a+" | Append, open or create for update at EOF(end of file)


