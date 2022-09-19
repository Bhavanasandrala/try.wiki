# Constant-class-properties  
To make class properties read-only, a const specifier is used. Since class objects are dynamic in nature, SystemVerilog provides two types of constants

1.Global constants  
2.Instance constants  

In both we use the 'const' keyword to declare the constant values.

## 1.Global Constants
During variable declaration, an initial value is assigned, such class properties known as global constants. The value of a variable can not be changed after the declaration of the variable.

![Untitled Diagram drawio (9)](https://user-images.githubusercontent.com/110509375/190963392-00671b65-63d5-4458-a32c-5f8e0bf8f00c.png)


**syntax**:  
class example;  
int a;  
**const** int b=2;  
endclass  


## 2.Instance Constants
During variable declaration, an initial value is not assigned, such class properties are known as instance constants. An instance constant allows a user to assign value in run time only once in the class constructor.

**syntax**:  
class example;  
int a;  
**const** int b;  
function new();  
b=9;  
endfunction  
endclass
