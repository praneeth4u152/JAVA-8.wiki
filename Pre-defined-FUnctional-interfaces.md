Major advantage of functional interface is we can use lambda expressions and avoid use of anonymous inner class

Consumer(java.util.function package) : It takes an argument of Type <t> and produces result but returns nothing .
void accept(T t)

Supplier(java.util.function package) : This interface has method get() which doent have any inputs and returns value of Type <T> -- means any value  

Function (java.util.function package) - The Function interface has an abstract method apply which takes argument of type T and returns a result of type R. 
public R apply(T t);

Predicate : will have single abstract method test which return boolean and it doent have arguments
boolean test();
Predicate<Integer> predicate1 = n -> n%2 == 0