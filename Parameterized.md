# parameterized classes
Parameterized classes are useful when the same class needs to be instantiated differently. The default parameter can be set in the class definition. These parameters can be overridden when it is instantiated.
The parameter value can be used to define a set of attributes in class. default values can be overridden by passing a new set of parameters during instantiation. this is called parameter overriding.

## Parameterized by value

**syntax**  
class Vector #(parameter WIDTH=1);   
  bit [WIDTH-1:0] data;  
endclass  

**Code Snippet**
**Output**

![parameter-value](https://user-images.githubusercontent.com/110509375/191565660-b167f2c8-9d3f-411e-9a77-3e67f1440a20.png)


## Parameterized by type(datatype)
Datatype is parameterized in this case and can also be over ridden in instantiated.

**syntax**  
class Stack #(parameter type T=int);  
  T items[64], idx=0;  
  function void push(input T val);  
  function T pop();  
endclass  

**Code Snippet**


**Output**

![parameter-type](https://user-images.githubusercontent.com/110509375/191565742-fb634e67-6592-4119-af22-5b065b5d3b36.png)


