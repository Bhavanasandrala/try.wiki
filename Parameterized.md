# parameterized classes
Parameterized classes are useful when the same class needs to be instantiated differently. The default parameter can be set in the class definition. These parameters can be overridden when it is instantiated.
The parameter value can be used to define a set of attributes in class. default values can be overridden by passing a new set of parameters during instantiation. this is called parameter overriding.

## Parameterized by value

**syntax**  
class Vector #(parameter WIDTH=1);   
  bit [WIDTH-1:0] data;  
endclass  

## Parameterized by type(datatype)
Datatype is parameterized in this case and can also be over ridden in instantiated.

**syntax**  
class Stack #(parameter type T=int);  
  T items[64], idx=0;  
  function void push(input T val);  
  function T pop();  
endclass  
