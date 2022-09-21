# OVer-riding Class Members
Base class or parent class properties and methods can be overridden in the child class or extended class by defining the class properties and methods with the same name as parent class in the child class will override the class members.

To override a method means that given a base class with a method, we can define a subclass which extends from that base class and then provide a new definition for the given method. By default, the subclass inherits the base class implementation of the method but should the programmer decide to change that definition by overriding it - simply listing a new version of that method, then the new version of the method will be used instead of the parent's.

**Code Snippet**

     module over_riding;
     BJT c;
      initial begin
      c=new();
      c.place = "mirafra";
      c.Team="BJT";//over-riding parent-class members 
      c.members = 8;
      c.place="Manipal";
      $display("contents after over-riding");
      c.display();
      end
     endmodule


**Output**

![Untitled Diagram drawio (24)](https://user-images.githubusercontent.com/110509375/191424728-bffbec08-ebde-45c7-ac42-a6225dda6d6f.png)


