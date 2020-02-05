https://javaconceptoftheday.com/java-8-interface-changes-default-methods-and-static-methods/

Befor Java 8 there was no implementation to the interface but in Java 8 we have default and static methods in interface .

default methods introduced to provide some additional functionalities to the interface without touching the classess that implementing interface .
stream() is default method introduced in Collection interface.

To avoid Diamond proble class which implement ultiple interface having same default method it is mandatory to write implementation of that method in class as well .

Static Methods
--------------

interface I
{
    void abstractMethod();           //Abstract Method
     
    default void defaultMethod()
    {
        System.out.println("It is a default method");
    }
     
    static void staticMethod()
    {
        System.out.println("It is a static method");
    }
}
 
class C implements I
{
    @Override
    public void abstractMethod() 
    {
        System.out.println("Abstract Method implemented");
    }
     
    //No need to implement defaultMethod()
     
    //Can't implement staticMethod()
}
Collection is an interface and Collections is an utility class containing only static methods which operate on Collection objects.

Java API developers have followed this pattern of supplying an utility class along with an interface to perform basic operations on such objects. But from Java 8, they have break this pattern by introducing static methods to interfaces.

With the introduction of static methods to interface, such utility classes will disappear and methods to perform basic operations will be kept as static methods in interface itself.