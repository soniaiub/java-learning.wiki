ASSIGNMENT#

WHAT IS CLASS?


In object-oriented programming , a class is a template definition of the method s and variable s in a particular kind of object . Thus, an object is a specific instance of a class; it contains real values instead of variables.

The class is one of the defining ideas of object-oriented programming. Among the important ideas about classes are:


A class can have subclasses that can inherit all or some of the characteristics of the class. In relation to each subclass, the class becomes the superclass.
Subclasses can also define their own methods and variables that are not part of their superclass.
The structure of a class and its subclasses is called the class hierarchy.

WHAT IS OBJECT?


An object can be a variable, a data structure, or a function. In the class-based object-oriented programming paradigm, "object" refers to a particular instance of a class where the object can be a combination of variables, functions, and data structures.                                                                                             


Creating Objects:   

                                                                                             
As mentioned previously, a class provides the blueprints for objects. So basically an object is created from a class. In Java, the new key word is used to create new objects.

. Each of the following statements taken from the CreateObjectDemo program creates an object and assigns it to a variable:

Point originOne = new Point(23, 94);
Rectangle rectOne = new Rectangle(originOne, 100, 200);
Rectangle rectTwo = new Rectangle(50, 100);                                                                                  

Difference between object and class:

There are many differences between object and class. A list of differences between object and class are given below:


There are many differences between object and class. A list of differences between object and class are given below:

No.	Object	
1)	Object is an instance of a clasSS.
2)	Object is a real world entity such as pen, laptop, mobile, bed, keyboard, mouse, chair etc.	
3)	Object is a physical entity.	
4)	Object is created through new keyword mainly e.g.
Student s1=new Student();	

5)	Object is created many times as per requirement.	
6)	Object allocates memory when it is created.	
7)	There are many ways to create object in java such as new keyword, newInstance() method, clone() method, factory method and deserialization.                          



	classs:
1)	Class is a blueprint or template from which objects are created.
2)	Class is a group of similar objects.
3)      Class is a logical entity.
4)	Class is declared using class keyword e.g.
class Student{}
5)	Class is declared once.
6	Class doesn't allocated memory when it is created.
7)	There is only one way to define class in java using class keyword.


Primitive Data Types:

The primitive data types in c language are the inbuilt data types provided by the c language itself. Thus, all c compilers provide support for these data types.

The following primitive data types in c are available:

• There are 8 primitive data types:
byte, short, int,non-primitive data types long, float, double,
char, boolean

byte: The byte data type is an 8-bit signed two's complement integer. It has a minimum value of -128 and a maximum value of 127 (inclusive).


short: The short data type is a 16-bit signed two's complement integer. It has a minimum value of -32,768 and a maximum value of 32,767 (inclusive)


int: By default, the int data type is a 32-bit signed two's complement integer, which has a minimum value of -231 and a maximum value of 231-1


long: The long data type is a 64-bit two's complement integer. The signed long has a minimum value of -263 and a maximum value of 263-1.


float: The float data type is a single-precision 32-bit IEEE 754 floating point.

double: The double data type is a double-precision 64-bit IEEE 754 floating point.


boolean: The boolean data type has only two possible values: true and false. Use this data type for simple flags that track true/false conditions. This data type represents one bit of information, but its "size" isn't something that's precisely defined


char: The char data type is a single 16-bit Unicode character.



• Primitive data are only single values; they
have no special capabilities. 


Non-primitive data types:

Non-primitive data types are not defined by the programming language, but are instead created by the programmer. They are sometimes called "reference variables," or "object references," since they reference a memory location, which stores the data. In the Java programming language, non-primitive data types are simply called "objects" because they are created, rather than predefined. While an object may contain any type of data, the information referenced by the object may still be stored as a primitive data type.




