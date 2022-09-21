# Static Properties and Methods
Class members can be created with the keyword static. class members with the keyword static are called as static class members. the class can have static properties and static methods (functions and tasks). a single copy of static variables is shared across multiple instances.

![Untitled Diagram drawio (25)](https://user-images.githubusercontent.com/110509375/191484831-213dbc2c-1e17-4732-b794-9e8446091446.png)

## Static Properties

The static variable declared inside a class with static keyword shares a single memory location across all class instances.  




**syntax**  
`static <data_type> <variable_name>`

## Static Methods

Static methods are the same as static variables that also follow class access rules and scope.

Static functions and tasks can not be virtual
They can access only static properties (static members) of a class. Accessing non-static members leads to compilation errors as it is illegal to use. But non-static functions or tasks can access static variables.
Both static methods and static members in a class can be accessed without creating an object.

**syntax**  
`static function <method_name>`