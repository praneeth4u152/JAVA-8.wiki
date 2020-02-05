https://javaconceptoftheday.com/java-8-lambda-expressions/

https://javaconceptoftheday.com/java-8-functional-interfaces/

Lambda Expressions are the one which replacess the interface implementation class having only single method. This can be achieved using anonymous class as well so Lambda expression replaces anonymous class as well 

(parameters) -> {statements}

Interface with only one method is called Functional Interface and it should be anotated with @FunctionalInterface . Examples of FUnctional interface are comparator,comparanble,runnable

Lambda Expressions are applicable only if interface is functional interface

@FunctionalInterface
interface I{
    Test(String s)
}
class A implements I{
@Override
Test(String s){
s.o.p(s)
}
}

Before Java 8 wih Anonymous class
Inside Main Class
-----------------
interface i = new interface {
                    @Override
                    Test(String s){
                        s.o.p(s);
                     }
              }
i.Test(s);

After Java 8
Inside Main Class
-----------------
interface i = (s) -> {s.o.p(s)};