# Copying Objects

There are 3 types of Copying Objects  

1.Class Assignment  
2.Shallow copy  
3.Deep copy  

![Untitled Diagram drawio (13)](https://user-images.githubusercontent.com/110509375/191171380-d1be9d92-d0c9-4b29-a0f2-bf32367083ed.png)

## 1.Class Assignment

With the class assignment both the original and copy class will point to same memory location. Any update to a variable from either of the classes will have impact on the other class.

**syntax**
a=new();
b=a;

## 2.Shallow Copy

When a class is shallow copied to another class, all the variables of the original class is copied to the copied class, with an exception of objects inside the class. In case the original class has a class object defined inside, that object would NOT be copied, only the handle for the object will be copied.This means the memory location of the object remain same. so if the object is updated from the copied class, this object value will be updated also for the original class.but if variable of copied class is update, it will NOT update the variable of the original class.

**syntax**  
a=new();
b=new a;

## 3.Deep Copy

SystemVerilog deep copy copies all the class members and its nested class members. That means it will copy all the members to a different memory location including the object inside the class. Any change in members of one of the class will have NO impact on another class member.

**syntax**  
a=new();
b=new();
b.copy(a);