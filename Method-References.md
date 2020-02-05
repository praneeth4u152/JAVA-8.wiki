https://javaconceptoftheday.com/java-8-method-references/

Method References are another form of calling Lambda Expressions . These can be used in calling static methods ,instance methods,constructor .

Static Methods
--------------
ClassName::MethodName

Instance Methods for Non existng class
---------------------------------------
ClassName::MethodName

Instance Method of defined class
--------------------------------
<reference variable::MethodName

https://i0.wp.com/javaconceptoftheday.com/wp-content/uploads/2019/03/Java8MethodReferences.png?ssl=1

EX:

        //Here Integer is static class
        Function<String, Integer> lambdaFunction = (String s) -> Integer.parseInt(s);
        System.out.println(lambdaFunction.apply("12"));         
        //Calling parseInt() method using method reference         
        Function<String, Integer> referenceFunction = Integer::parseInt;
        System.out.println(referenceFunction.apply("12"));
*******************************************************************    
        //Here String is a class of non existing
        Function<String, String> lambdaFunction = (String s) -> s.toLowerCase();
        System.out.println(lambdaFunction.apply("JAVA"));
         
        //Calling toLowerCase() method using method reference         
        Function<String, String> referenceFunction = String::toLowerCase;
        System.out.println(referenceFunction.apply("JAVA"));
*****************************************************************
Company c = new Company("My_Company");
         
        //Calling getName() of c using lambda         
        Supplier<String> lambdaSupplier = () -> c.getName();
        System.out.println(lambdaSupplier.get());
         
        //Calling getName() of c using method reference         
        Supplier<String> referenceSupplier = c::getName;
        System.out.println(referenceSupplier.get());