# Copying Objects

There are 3 types of Copying Objects  

[1.Class Assignment](https://github.com/Bhavanasandrala/try/wiki/Copying-Objects#1class-assignment)  
[2.Shallow copy](https://github.com/Bhavanasandrala/try/wiki/Copying-Objects/#2shallow-copy)  
[3.Deep copy](https://github.com/Bhavanasandrala/try/wiki/Copying-Objects/#3deep-copy)  

![Untitled Diagram drawio (16)](https://user-images.githubusercontent.com/110509375/191187874-0698167d-5015-4a78-ae15-676b20ea253a.png)


## 1.Class Assignment

With the class assignment both the original and copy class will point to same memory location. Any update to a variable from either of the classes will have impact on the other class.

**syntax**  
a=new();  
b=a;    

**Memory Allocation of Class Assignment**


![Untitled Diagram drawio (23)](https://user-images.githubusercontent.com/110509375/191420357-e3175f7b-6a01-487e-8e37-9e58886c0ef9.png)







In the above memory allocation we have say that p1 and p2 are sharing same memory and if we change one variable in one class(p1) it will be updated in other class(p2) also.

**Code Snippet**

    module assignment;
    Mirafra p1;  
    Mirafra p2;  

    initial begin
    p1=new();
    $display("contents of p1 before changes");
    p1.display();
    p2=p1;
    $display("contents of p2 before changes");
    p2.display();
    p2.c="BJT";
    p2.pk.a="Team3";
    p2.pk.b=4;
    p2.d=8;
    $display("contents of p1 after changes");
    p1.display();
    $display("contents of p2 after changes");
    p2.display();
    end
    endmodule

**Output**

![class-assignment](https://user-images.githubusercontent.com/110509375/191419126-3d556014-f57e-4f96-83a3-4753769f064c.png)



## 2.Shallow Copy

When a class is shallow copied to another class, all the variables of the original class is copied to the copied class, with an exception of objects inside the class. In case the original class has a class object defined inside, that object would NOT be copied, only the handle for the object will be copied.This means the memory location of the object remain same. so if the object is updated from the copied class, this object value will be updated also for the original class.but if variable of copied class is update, it will NOT update the variable of the original class.

**syntax**    
a=new();  
b=new a;  

**Memory Allocation for Shallow Copy**

![memory allocation for shallow copy](https://user-images.githubusercontent.com/110509375/191180549-5aef984e-3d20-4dc8-ae49-429ebfbde17e.png)

In the above figure we can that memory allocation in p1 and p2 is same but variables change is updated only in the handle variables.

**code snippet**

    module shallow;
    Mirafra p1;
    Mirafra p2;
     initial begin
     p1 =new();
     $display("contents of p1");
     p1.display();

     p2 =new p1;
     $display("contents of p2");
     p2.display();
     p2.c="BJT";
     p2.ar.a="Team3";
     p2.ar.b=4;
     $display("diplay contents of p1");
     p1.display();
     $display("diplay contents of p2");
     p2.display();
     end
    endmodule 
    
**Output**

![Untitled Diagram drawio (18)](https://user-images.githubusercontent.com/110509375/191252256-4ffdfd48-42c8-44ff-a1ec-3c8e8dfd152f.png)


## 3.Deep Copy

SystemVerilog deep copy copies all the class members and its nested class members. That means it will copy all the members to a different memory location including the object inside the class. Any change in members of one of the class will have NO impact on another class member.

**syntax**  
a=new();  
b=new();  
b.copy(a);  

**Memory Allocation of Deep Copy**

![Deepcopy](https://user-images.githubusercontent.com/110509375/191184281-b17e2055-da0b-46d7-8df6-d01f1e32bd85.png)

In the above figure we can see p1 and p2 has different memories so if change or update any varibale only that class is updated because of different memory locations.

**Code snippet** 

    module deep;  
    branches p1;  
    branches p2;  
     initial begin  
     p1=new();
     p2=new();
     p2.deep(p1);//deep copy
     $display("contents of branch p1 before changes");
  
     p1.disp();
  
     $display("contents of branch p2 before changes");
  
     p2.disp();
     //changing the values of p1 and p2
     p1.pk.a="BJT";
     p2.pk.a="Mirafra-Teams";

     p1.c="Manipal";
     p2.d=9;

     p2.c="Hyderabad";
     p1.d=8;

     $display("contents of branches p1 after changes");
     p1.disp();
     $display("contents of branches p2 after changes");
     p2.disp();
     end
    endmodule 

 **Output**

![Untitled Diagram drawio (17)](https://user-images.githubusercontent.com/110509375/191194036-4e5e28a6-5dba-4aad-8555-72a4cc2d90d3.png)




