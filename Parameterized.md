# parameterized classes
Parameterized classes are useful when the same class needs to be instantiated differently. The default parameter can be set in the class definition. These parameters can be overridden when it is instantiated.
The parameter value can be used to define a set of attributes in class. default values can be overridden by passing a new set of parameters during instantiation. this is called parameter overriding.

## Parameterized by value

**syntax**  
class Vector #(parameter WIDTH=1);   
  bit [WIDTH-1:0] data;  
endclass  

**Code Snippet**

    class mirafra #(parameter int branch=32,employes=32);
    bit [branch-1:0]b1;
    bit [employes-1:0]b2;
    function new();
     b1=13;
     b2=25;
    endfunction
    endclass
    module value;
    manipal p1;
    manipal p2;
     initial begin
     p1=new();
     $display("contents of p1 before value changes");
     p1.disp();
     p2=p1;//classs-assignment
     $display("contents of p2 before value changes");
     p2.disp();
     p1.m.b2=4;
     p2.x="BJT";
     p2.y=8;
     $display("contents of p1 after value changes");
     p1.disp();
     $display("contents of p2 after value changes");
     p2.disp();
     end
    endmodule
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

    class data #(parameter int a=128,type team=string);//parameter declaration
    bit [a-1:0]d;
    team c;
    function new();
    d=8;
    c="Mirafra";
    endfunction
    endclass

    module test;
    pack t1,t2;
     initial begin
     t2=new();
     $display("contents of t2 before value changes");
     t2.display();
     t2.dt.d=3;
     t2.dt.c="Teams";
     t1=new t2;//shallow copy
     $display("contents of t1 before value changes");
     t1.display();
     t1.y=8;
     t2.x="BJT";
     $display("contents of t1 after value changes");
     t1.display();
     $display("contents of t2 after value changes");
     t2.display();
     end
    endmodule

**Output**

![parameter-type](https://user-images.githubusercontent.com/110509375/191565742-fb634e67-6592-4119-af22-5b065b5d3b36.png)


