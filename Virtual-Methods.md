# Virtual Methods
SystemVerilog Methods declared with the keyword virtual are referred to as virtual methods.

![virtual](https://user-images.githubusercontent.com/110509375/191583969-4518ca96-6726-42ab-bc95-f11e618e4150.png)
  
Virtual Methods are two types    
[1.Virtual Functions](https://github.com/Bhavanasandrala/try/wiki/Virtual-Methods#virtual-function)   
[2.Virtual Tasks](https://github.com/Bhavanasandrala/try/wiki/Virtual-Methods#virtual-task)

## Virtual Function

A function declared with a virtual keyword before the function keyword is referred to as virtual Function, we use the virtual in base(parent)class function then only child class gets executed.

**Code Snippet**

    class packet;
    string a;
    int b;

    function new();
    a="Team";
    b=4;
    endfunction

    virtual function void  display();
    $display("a=%0d",a);
    $display("b=%0d",b);
    endfunction
    endclass
    module example;
     initial begin
     p2=new();
     p3=new();
     pp0=p2;
     pp1=new p3;
     //p1.display();
     pp0.display();
     pp1.display();
     //p3.e=7;
     //pp1.display();
     end
    endmodule

**Output**

![virtual-function](https://user-images.githubusercontent.com/110509375/191581515-4db81e3d-30be-48a9-9dd4-b242b5a49cfc.png)

## Virtual Task

Task declared with a virtual keyword before the task keyword is referred to as virtual task
 
 

 
