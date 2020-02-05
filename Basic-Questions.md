
-->
yield() 
-------
      Thread.yield()  : public static native void yeild()

	pause the execution of current thread which is running (yield is called in running thread) and give chance to other threads having same or higeher priority.If there is no waiting thread or all waiting threads have low priority then this threads continues

join() 
------
      t.join() -- public final void join(), public final void join(long ms), public final void join(long ms,int ns)

	waits until completion of currently executing thread and joins to the end of current running thread .
	Here there are two threads t1 and t2 running  then t1 calls t2.join() means t1 calls join method on t2 . then immediately t1 goes to wait and waits completion of t2 and after completion of t2 t1 gets chance based on priorities ... If we give ms then thread t1 is gng to wait with specified time .
	While t1 is waiting there is hance of InterruptedException(checked exception) if some other thread interrupts . If waiting thread got interrupted then tht thread comes to runnable state .

	May be t.join is called inside run of other thread

-->Thread.currentThread() gives currentThread reference.

-->
sleep()
-------
	Thread.sleep() --(public static native voiid sleep(long ms),         public static void sleep(long ms,int ns))

	When a thread is sleeping there is chance of InterruptedException
	
-->public void interrupt()
	A thread which is in sleeping or waiting thread can be interrupted by other thread.
	MyThread t = new MyThread();
	t.start();
	t.interrupt();
	
	If interrupt is called on target thread which is not in sleep state we get no exception and it waits until target thread enters sleeping/waiting state and raises Interrupted Exception
	
	get hold of on thread in other thread	
		create static Thread variables
			static MyThread mt;
			
			Inside other thread call mt = Thread.currentThread();
			
-->Default priority of thread is 5(NORM_PRIORITY)

-->Thread which is expecting for updation of snippet will call wait() inorder to wait till update happended

-->Thread which is performing updation , after performing updation ill call notify(),notifyAll();

-->wait(),notify(),notifyAll() present in Object class because Thread can call wait,notify,notifyAll method on any java object from synchronize area only so it is present on Object class
	Thread when want to call wait/notify/notifyAll on any Object then Thread shud be owner of this object means if and only if thread has lock on this object else Thread raises IllegalMonitorStateException(runtime exception)
	If a  Thread call wait() on any object then immediately thread goes to wait state and releases lock of tht object.
	If a Thread call notify(),notifyAll() on any object then thread releases lock but may not be immediately and then waiting thread waits till it gets lock on tht object and continues .
	
-->public final void wait() throws InterruptedException

-->public final native void wait(long ms) throws InterruptedException

-->public final void wait(long ms,int ns) throws InterruptedException

-->public final native void notify()

-->public final native void notifyAll()


-->Daemon THreads run in background to provide services to User Threads ,If no User Threads then JVM terminates Daemon Thread..If you want to make a user thread as Daemon, it must not be started otherwise it will throw IllegalThreadStateException.
 TestDaemonThread1 t3=new TestDaemonThread1();  
  
  t3.setDaemon(true);//now t3 is daemon thread  
  
  --> ExecutorService executor = Executors.newFixedThreadPool(5);//creating a pool of 5 threads  
  executer.execute(ThreadClass Object)

Q.  Can we make array volatile in Java?
Yes, you can make an array volatile in Java but only the reference which is pointing to an array, not the whole array. 
What I mean, if one thread changes the reference variable to points to another array, that will provide a volatile guarantee, but if multiple threads are changing individual array elements they won't be having happens before guarantee provided by the volatile modifier.

Q.  What is the right data type to represent a price in Java? 
BigDecimal if memory is not a concern and Performance is not critical, otherwise double with predefined precision.

Which of the following is tightly bound ? Inheritance or Composition ?
Ans. Inheritence.

Q.  Difference Between this() and super() ?
Ans. 1.this is a reference to the current object in which this keyword is used whereas super is a reference used to access members specific to the parent Class. 
2.this is primarily used for accessing member variables if local variables have same name, for constructor chaining and for passing itself to some method whereas super is primarily used to initialize base class members within derived class constructor. 

Q.  Does a class inherit the constructor of its super class?
Ans. No.

what is covariant return type? 
Ans. co-variant return type states that return type of overriding method can be subtype of the return type declared in method of superclass. it has been introduced since jdk 1.5


Q.  Why java doesn't support multiple Inheritance ?

Ans. class A {
      void test() {
          System.out.println("test() method");
      }}

class B {
         void test() {
            System.out.println("test() method");
         }}

Suppose if Java allows multiple inheritance like this,

class C extends A, B {
}

A and B test() methods are inheriting to C class.

So which test() method C class will take? As A & B class test() methods are different , So here we would Facing Ambiguity.

Q.  What will happen if class implement two interface having common method?
Ans. That would not be a problem as both are specifying the contract that implement class has to follow.
If class C implement interface A & interface B then Class C thing I need to implement print() because of interface A then again Class think I need to implement print() again because of interface B, it sees that there is already a method called test() implemented so it's satisfied.

Q.  Are constructors inherited? Can a subclass call the parent's class constructor? When?
Ans. You cannot inherit a constructor. That is, you cannot create a instance of a subclass using a constructor of one of it's superclasses. One of the main reasons is because you probably don't want to override the superclasses constructor, which would be possible if they were inherited. By giving the developer the ability to override a superclasses constructor you would erode the encapsulation abilities of the language.


What is a Annotation and why is it used ?
Annotations are introduced in Java 5.Annotation is just a meta-data. Compiler sees annotation just like any other access modifiers like public,private etc..
When it encounters annotation, the annotation processor generally uses the Reflection API to inspect the elements being compiled and may simply run checks on them, modify them, or generate new code to be compiled.
Annotation is just a small plug-in attached to class, method, variable etc…

@Override is an example of the first; it uses the Reflection API to make sure it can find a match for the method signature in one of the superclasses and uses the Messagerto cause a compile error if it can't.

Even if I don’t put @Override, code works properly without any issue. So what’s the advantage and what does this annotation stand for? @Override tells the compiler that this method is an overridden method (metadata about method) and if any such method does not exist in parent class, then throw a compiler error (method does not override a method from its super class). 

Annotation gives standard way of defining metadata in code. 

Advantages:
Annotations are very powerful and Frameworks like spring and Hibernate use Annotations very extensively for logging and validations.
Annotations can be used in places where marker interfaces are used.


How do you convert bytes to String? 
you can convert bytes to the string using string constructor which accepts byte[], just make sure that right character encoding otherwise platform's default character encoding will be used which may or may not be same.

Which data structure HashSet implements ?
Hashset implements hashmap internally.

What is difference between array & arraylist?
Array is collection of similar type of objects and fixed in size.
Arraylist is collection of homogeneous and heterogeneous elements.


What is the Properties class?
Properties is a subclass of Hashtable. It is used to maintain lists of values in which the key and the value is String.

What is Difference between Iterator and  ListIterator?
Ans : Both are used to retrieve the data from collection. Iterator only traverse in forward direction, but ListIterator can traverse in both forward and backward direction. ListIterator has hasPrevious() and previous() method which is not available in Iterator.

Q. Difference between synchronized  block and synchronized method ?
Ans : Synchronized Method defines a self contained block and  its easy to handle in multi-threaded environment. Both act as similar; there is no major advantage over each other. The difference is that a synchronized block can choose which object it synchronizes on. A synchronized method can only use 'this' (or the corresponding Class instance for a synchronized class method).


Q. How to get the session factory object in hibernate?

Ans : By the use of buildSessionFactory() method  .Syntax as below.

  SessionFactory factory= new Configuration().configure().buildSessionFactory();

Q. Difference between java.util.date and java.sql.date ?
Ans : As we know every database support most three form of entry i.e. date, time and  timestamp. In java JDBC having all those supports using java.sql.Date, java.sql.Time,java.sql.TimeStamp. Internally all these JDBC classes extends java.util.Date.

Q. What is the Difference between get() and load() in hibernate ?
Ans :. Both method s are used to get/fetch the records from database.
 The  get() method will return null , if the data not found. The load() method always returns proxy and it supports lazy loading.

Q. Difference between page and page context in jsp ?
Ans : As we know both are implicit object of JSP. Page is a type java.lang.Object and it’s an instance of generated servlet from “this” JSP, but PageContext is a type of javax.servlet.jsp.PageContext. PageContext is used for storing and retrieving page-related information and sharing objects within the same translation unit and same request.

Q. What are the types of class loaders in Java?

Ans  :  As per my knowledge there are basically 3 types of class loader like bootstarp classloader,extension class loader and system class loader.
Bootstrap Class Loader
Bootstrap class loader loads java’s core classes like java.lang, java.util etc. These are classes that are part of java runtime environment. Bootstrap class loader is native implementation and so they may differ across different JVMs.

 Extensions Class Loader
JAVA_HOME/jre/lib/ext contains jar packages that are extensions of standard core java classes. Extensions class loader loads classes from this ext folder. Using the system environment propery java.ext.dirs you can add ‘ext’ folders and jar files to be loaded using extensions class loader

System Class Loader
Java classes that are available in the java classpath are loaded using System class loader


Q. What is difference between static and init block in java.
Ans:  static block gets called only once when class is loaded into jvm, but everytime when object is created using new, init block gets called.

Q. Can a static block throw exception?
Ans : Yes. We can throw checked exception.

Q. What will happen if you put return statement or System.exit () on try or catch block? Will finally block execute?
Answer of this tricky question in Java is that finally block will execute even if you put a return statement in the try block or catch block but finally block won't run if you call System.exit form try or catch.


Question: What do the expression 1.0 / 0.0 will return? will it throw Exception? any compile time error?
Ans: Double.INFINITY, NaN, and -0.0 and other rules that govern the arithmetic calculations involving them. The simple answer to this question is that it will not throw ArithmeticExcpetion and return Double.INFINITY. Also, note that the comparison x == Double.NaN always evaluates to false, even if x itself is a NaN. 

What will happen if we put a key object in a HashMap which is already there?
HashMap  internally uses Entry object, which contains both Key and Value. Now Java will take Key object form each entry and compare with this new key using equals() method, if that return true then value object in that entry will be replaced by new value.

How do you ensure that N thread can access N resources without deadlock
The key point here is ordering, if you acquire resources in a particular order and release resources in the reverse order you can prevent deadlock.


Q. What is difference between iterator access and index access?
Ans : Basically iterator access process the traverse operation through each element, where index access process access direct the element by using the index.

Q. Why character array is better than string for storing password in java?
Ans : Because, character array stores data in encrypted format which is not readable by human. But,the string stores the data in human readable format which is not secure.

Q. What is Java Reflection API?
Ans  : Reflection is one of the most powerful api which help to work with classes, methods and variables  dynamically. Basically it inspect the class attributes at runtime. Also we can say it provides a metadata about the class. 

Q. What is the difference between Serializable and Externalizable interfaces? 
Ans : Both interfaces are used for implement serialization. But, the basic difference is Serializable interface does not have any method (it’s a marker interface ) and Externalizable interface having 2 methods such as readExternal() and writeExternal(). Serializable interface is the super interface for Externalizable interface. 


Q. What is static and instance variables and methods ?
Ans : Static variables are per class but the instance variables are per object. All object share a single copy of static variable. In case of static method , no need of object creation for calling static method. The static method can directly call by using class name. Instance method need object for calling.



Q. What is dynamic loading and static loading of java class ?
Ans : Dynamic class loading is by Class.forName() , which loads the class dynamically. Also you can use reflection for dynamic class loading. But, the static class loading is working by using ‘new’ keyword.


Q. What is Hibenate 3 best benfits ?

1.     It reduces the developer effort to writing queries.
2.     Its easy to use with relational object which maps with java class and database relation.
3.     Query tuning is not required and it implements separates cache which is reason for better performance.
4. Supports lazy loading and hence fetches results faster than JDBC code.


Q. What is serialVersionUID ?
Ans :- This maintain version number in complied class. It’s useful during deserialization process. During deserialization it maintains the similar copy as similar as serialization process.


Q.how to find duplicate records in a table ?
select column_name, count(column_name)
from table
group by column_name
having count (column_name) > 1;


Q. Display the name of the emp who is getting         10th maximum salary
Solution to finding the 2nd highest salary in SQL
Now, here is what the SQL will look like:
SELECT MAX(Salary) FROM Employee
WHERE Salary NOT IN (SELECT MAX(Salary) FROM Employee )
The above problem can be solved using correlated subquery

SELECT * /*This is the outer query part */
FROM Employee Emp1
WHERE (N-1) = ( /* Subquery starts here */
SELECT COUNT(DISTINCT(Emp2.Salary))
FROM Employee Emp2
WHERE Emp2.Salary > Emp1.Salary)

Suppose you need 3rd highest salary then in above query replace N with 3. you will get 3rd highest salary record.
Find the nth highest salary in Oracle using RANK
Oracle also provides a RANK function that just assigns a ranking numeric value (with 1 being the highest) for some sorted values. So, we can use this SQL in Oracle to find the nth highest salary using the RANK function:

select * FROM (
select EmployeeID, Salary
,rank() over (order by Salary DESC) ranking
from Employee
)
WHERE ranking = N;


Q. SQL Query to find Max Salary from each department.

SELECT DeptID, MAX(Salary) FROM Employee  GROUP BY DeptID.



Q. How do you find all employees which are also manager? .

SELECT e.name, m.name FROM Employee e, Employee m WHERE e.mgr_id = m.emp_id;

One follow-up is to modify this query to include employees which don't have a manager. To solve that, instead of using the inner join, just use left outer join, this will also include employees without managers.

Q.Difference between UNION and UNION ALL command in SQL

1) Both UNION and UNION ALL are used to combine result of two separate SQL query, it could be on same table or different table but data should be same. E.g. if product_id is used in two table e.g. Product and Order, then two sql queries which pulls product_id from these two table can be combined using UNION or UNION ALL.

2) Key difference between UNION and UNION ALL is that former will remove duplicates but later will keep them. In another words, UNION is equal to running distinct on output of UNION ALL. For example, if product_id 10 is returned by both of SQL query then it will only appear once if you use UNION and appear twice if you use UNION ALL.

3) Due to above difference query execution time of UNION ALL is smaller than UNION, which means former runs faster than later. So if you want faster output and don't care of duplicates use UNION ALL.


Q. Difference between Primary and Foreign key in table

1) One of the major difference between these two keys is that primary key enforces clustered index, which is the actual physical order of how data is stored in the disc. On the other hand, Foreign key doesn't create a clustered index in the table.

2) The primary key is unique in the table. So a table cannot contain more than one row with the same primary key, but that's not required for foreign key. You can have more than one rows in a table with same foreign key e.g. all employees will have a unique id but many of them working for the same department will have the same dept_id.

3) Foreign key helps to maintain the integrity of related tables in the database. For example, it's not possible to delete a department, unless a single employee is referring that.

Similarly, you cannot insert the data in the secondary table if a row with the primary key doesn't exist in Primary key e.g. adding a non-existent department to an employee's profile. This is also known as referential integrity in the database.

3) Another key difference between the primary and foreign key in a table is that primary key cannot accept null, but the foreign key can accept multiple values.

4) The Primary key uniquely identifies a record in the table, but the foreign key can not be used for that purpose


Q.Difference between SQL Date and java.util.Date in Java
Ans: Main difference between SQL data i.e. java.sql.Date and util date i.e. java.util.Date is that SQL Date only contains date part and not time part but util date contains both date and time part. 



Q. What is benefit of using PreparedStatement in Java
1. PreparedStatement allows you to write dynamic and parametric query.
1.By using PreparedStatement in Java you can write parametrized sql queries and send different parameters by using same sql queries which is lot better than creating different queries

2. PreparedStatement is faster than Statement in Java
One of the major benefits of using PreparedStatement is better performance. PreparedStatement gets pre compiled
In database and there access plan is also cached in database, which allows database to execute parametric query written using prepared statement much faster than normal query because it has less work to do. You should always try to use PreparedStatement in production JDBC code to reduce load on database

PreparedStatement prestmt = conn.prepareStatement("select banks from loan where loan_type=?");
prestmt.setString(1,loanType);

3. Prepared Statement prevents SQL Injection attacks in Java

4. At last Prepared Statement queries are more readable and secure than cluttered string concatenated queries.


Q. What is JDBC database Connection Pool? How to setup in Java?
Ans : Well JDBC connection pool maintains pool of JDBC connection which is used by application to query database. Since JDBC connection are expensive it take time to create them which can slow response time of server if created during request time. Creating them on application start-up and reusing them result in better performance

Q. What is difference between Statement, Prepared Statement and Callable Statement in Java?
Ans: Main difference between Statement and PreparedSatement is performance and avoiding SQL Injection as we have seen in Benefits of using Prepared Statement in Java. While Callable Statement has very specific use in JDBC and used to call stored procedure from Java program.






********************************************************************************************************************************************************************************************************************************************************************************************************************************************************************************************************************************************************************************************************************************************************************************************************************************************************************************************************************************************************************


E:\Csuite\Managed_Controlled\Release\Bootstrap\database\dbObject-r18\tomcat_lib_new_jars


-->Send Redirect only control will be transfered not values wheras for forward values will be traansfered so we use forward() in case of two war communication.

-->When you invoke a forward request, the request is sent to another resource on the server, without the client being informed that a different resource is going to process the request. This process occurs completely with in the web container. When a sendRedirtect method is invoked, it causes the web container to return to the browser indicating that a new URL should be requested. Because the browser issues a completely new request any object that are stored as request attributes before the redirect occurs will be lost. This extra round trip a redirect is slower than forward. 

-->Interceptors are triggered before (and/or) after hitting the action. In this scenario we will write an interceptor which take care identifying the whether user is having valid session or not.
<error-page>
<error-code>404</error-code>
<location>/style/error.jsp</location>
</error-page>

-->JVM is platform dependent,The JVM must be platform dependent to
allow your Java to run on the specific platform(converts byte code
into binary executable of particular platfrm)

-->Serialization is the process where an object internal state is
transformed into stream of bytes, as static variables are class
memebers they cant be serialized.
	import java.io.*;
	
	class SpecialSerial implements Serializable {
	    volatile int x = 14;
	    transient int y = 2;
	    static int z = 9;
	
	    public static void main (String[] args) throws Exception {
	        SpecialSerial obj = new SpecialSerial();
	
	        obj.x = 1;
	        obj.y = 2;
	        obj.z = 3;
	        ObjectOutputStream objOut = new ObjectOutputStream(new
FileOutputStream("SpecialSerial.obj"));
	        objOut.writeObject(obj);
	
	        ObjectInputStream objIn = new ObjectInputStream(new
FileInputStream("SpecialSerial.obj"));
	        obj = (SpecialSerial)objIn.readObject();
	
	        System.out.println(obj.x + " " + obj.y + " " + obj.z);
	    }
	}



Whenever we throw any error like throw Error() inside catch then that
we get error ;
catch(Error e){
throw new Error();
//System.out.println("inside main ArithmeticException");
//e.printStackTrace();
}
will not be executed for any exception
If no catch statement present then stack trace of exception will be
generated if exception raise in try, if catch statement present then
catch statements will be executed
Statement	
Use for general-purpose access to your database. Useful when you are
using static SQL statements at runtime. The Statement interface cannot
accept parameters.

PreparedStatement
Use when you plan to use the SQL statements many times. The
PreparedStatement interface accepts input parameters at runtime.

CallableStatement
Use when you want to access database stored procedures. The
CallableStatement interface can also accept runtime input parameters.

function will return only one value whereas procedure may or may not
return value and it may return more than one value.
function can be called in between sql statements and normally used for
computation statements and procedure for executing bussiness logic
Encapsulation is the process of hiding data member and its
functionality on data members.
Abstraction is the interface which hides the inner functionality.
Let me explain you with an example...
Lets say there is switch button.. We know that if press it on... it
will work if i press it off.. it ss work.. the switch which is
given to you is an abstraction as it is hiding inner details... and
wires inside the switch and how there wires are working... all are
hidden from us.. is an encapsulation.


Abstraction means hiding the internal details and just exposing the
functionality. For Example:-When you change the gear of your car, you
know the gears will be changed without knowing how they are
functioning internally.Abstraction focuses on the outside view of an
object (i.e. the interface)

Encapsulation means put the data and the function that operate on that
data in a single unit(information hiding) .Encapsulation prevents
clients from seeing its inside view, where the behavior of the
abstraction is implemented.
hashCode()
As you know this method provides the hashcode of an object. Basically
the default implementation of hashCode() provided by Object is derived
by mapping the memory address to an integer value. If look into the
source of Object class , you will find the following code for the
hashCode.
public native int hashCode();
It indicates that hashCode is the native implementation which provides
the memory address to a certain extent. However it is possible to
override the hashCode method in your implementation class.
equals()
This particular method is used to make equal comparison between two
objects. There are two types of comparisons in Java. One is using “=
=” operator and another is “equals()”. I hope that you know the
difference between this two. More specifically the “.equals()” refers
to equivalence relations. So in broad sense you say that two objects
are equivalent they satisfy the “equals()” condition. If you look into
the source code of Object class you will find the following code for
the equals() method.

JSP has server side components servlets and client side component
html.Jsp supports only http protocal whereas servlet supports other
protocals aswell.servlets takes less time to compile as it directly
converts to class file wheras jsp first converted to java code and
then class file.Both can be used to achieve server side functionality
but jsp is used mostly for presentation  purpose.

--> Difference between application server and web server? A Web server
exclusively handles HTTP requests, whereas an application server
serves business logic to application programs through any number of
protocols and can return enterprise applications also. Tomcat is Web
server and Jboss is Application Server. Services provided by
enterprise software(application) are typically business-oriented tools
such as online shopping and online payment processing, interactive
product catalogue, automated billing systems.

-->Can we include servlet into a java project? Yes, but in-order to
run servlet we need web container which provides methods of life cycle
of servlet. If   we include a servlet in java project it can compile
servlet but it will not run.

--> Can we call servlet life cycle methods? Yes we can call them, among
those init() and destroy are called by servlet container we override
them by calling those methods

--> Can we call destroy() from init()?Yes, we can call destroy method
from init method without any worry. Destroy method will be called up
as calling any other method. Request shall still be process afterwards
through service method (doGet, doPost etc). Because calling destroy
method doesnt mean the killing the servlet instance. Calling the init,
service and destroy method is in the specification of servlet
lifecycle. So we can not alter those specification through outside.
Once the servlet container thinks the servlet is of no use at some
time(at the server shutdown) the container surely will be calling up
the destroy method prior to destroy the servlet instance.
visibility: hidden hides the element, but it still takes up space in
the layout.
display: none removes the element completely from the document. It
does not take up any space, even though the HTML for it is still in
the source code.
'equals()' method check for the content equivality but == checks object instance
S1=”abc”,s2=”abc,s3 = new String(“abc”),s4= newString(“abc”);
s1==s2(false),s1.equals(s2)(true),s1.equals(s3)(true),s3.equals(s4)(true),s3==s2(false)

  --> Dynamic Binding vs Static Binding
If there are classes as follows
Class A{
int num = 10;
int get(){
return num;
}
}

Class B extends A
{
int num = 20;
int get(){
return num;
}
}
A a = new A();
A a1 = new B();

Static Binding: Static / Early binding is compile time binding. It
means at compile time jvm decides which class member or method is
preferred to call.
e.g.
a.num will be 10 and
a1.num will be 10

Dynamic binding : Late binding si run time binding. At run time jvm
decides which method to call, depending on object type. In this case
a.get() will return 10
a1.get() will return 20



A superclass cannot be cast downwards to any subclass
(this is unreasonable because subclasses might have capabilities a
superclass does not)

-->Why we use inner classes?
Inner classes are mainly used to encapsulate the data, inner class is
basically used for binding the one class into
another class.

-->What are abstract classess provided by java?
java.io.InputStream
java.io.OutputStream
java.io.Reader
java.io.Writer


-->What is public static void main?
  public - so that any class can access it ,   static - so that the
JVM can access it without the need to instantiate the class object ,
void - because it does not return anything ,  main - this is just the
method name
-->What is System.out.println in java?
Out is reference variable of print stream class and println is public
method  to print the data in printstream class.System is a built in
class which as predefined methods which provide facilities like input
and output it cannt be inherited as this is final

-->What is oops in java
Java is a programming language tht follow oops . . In oops world,
everything we can see in items of object. Data members and methods can
be accessed through objects.with this we can achieve
polymorphism,encapsulation,inheritance Object oriented programming
languages are the programming languages which uses objects for there
programming paradigms, or we can say that both of  these are the
language which are object oriented.
Java supports multiple inheritence with interface,if we extend more
than one class there will be confusion to which method it shud call if
both classess have same methods but in imlementing it wont happen as
we
-->Encapsulatioon?
It is data hiding, means it hides data and its members  accessing from
outside class with hellp of modifiers.It is hiding the data within the
class and making it available through methods.

We have a method viz.   display() in A, we are overridding that in B
and C. If D extends that two classes then if I call the display() then
there will be ambiguity. To call which version of display().
class Base{
  int i =99;
  public int getI(){
    return i;
  }
}
class Derived extends Base{
  int i =-1;
  public int getI(){
    return i;
  }
}
Base b = new Derived() b here is of type Derived. The Java runtime
will realize b's type and invoke the amethod created closest to
Derived(b.getI()); and b.i will call Base bcas . b.i is saying
((Base).i) meaning it will reference the Base's i variable and not the
Derived i.

Beside mthod main there shud be return type void otherwise  compiler
will through error no return type.we can interchange public and static
position in PSVM,if theere is no P or S the at run time u get error no
main methodu can overload and override main method.but only the class
which is compiled will act as main
-->Abstraction?
Abstraction is the hiding non essential features and  showing essential features
Q1) What is polymorphism?
 The abiltiy to define more than one function with the same name is
called Polymorphism. In java,c++ there are two type of polymorphism:
compile time polymorphism (overloading) and runtime polymorphism
(overriding).

When you override methods, JVM determines the proper methods to call
at the program’s run time, not at the compile time. Overriding occurs
when a class method has the same name and signature as a method in
parent class.
Overloading occurs when several methods have same names with
Overloading is determined at the compile time.
Different method signature and different number or type of parameters.
Same method signature but different number of parameters.
Same method signature and same number of parameters but of different type


•	hashCode()
•	equals()
These methods are available in the Object class and hence available to
all java classes.Using these two methods, an object can be stored or
retrieved from a Hashtable, HashMap or HashSet.
hashCode() method
This method returns a hashcode value as an int for the object. Default
implementation for hashcode() should be overridden in order to make
searching of data faster. The implementation of hashCode() method for
an user-defined object should be calculated based on the properties of
the class which we wish to consider.
equals() method
This method returns a boolean which specifies whether two objects are
equal or not. The default implementation of equals() method given by
the Object Class uses the '==' operator to compare two object
references, and returns true only if they refer to the same object.
But, we can meaningfully re-define this equals() method to have en
equality check based on our own criterias.


3.what is MVC architecture.

 Model        : Represents application data and business rules to
manipulate such data.
View          : Defines the way data is presented to the user.
Controller : Intercepts requests from view and passes them to model
for appropriate action, redirects to the appropriate view after the
action is done.
String pooling is part of heap memory, string literals will be stored
in string pool memory.
 This is a class which can be instatiated only once.
Public class Singleton
{
  private static single = new Singleton();

  Private Singleton();
 {}
}

The JVM has a heap that is the runtime data area from which memory for
all class instances and arrays are allocated. It is created at the JVM
start-up. Non-Heap Memory, which is used by Java to store loaded
classes and other meta-data

For a singleton class, the constructor is made private and
a static variable is used for instatiating the class.
 Java Developer Kit contains tools needed to develop
the Java programs, and JRE to run the programs. The tools
include compiler (javac.exe), Java application launcher
(java.exe), Appletviewer, etc…


-->What is collections.

 The Collections Framework provides a well-designed set of interfaces
and classes for storing and manipulating groups of data as a single
unit,
Arraylist provide random access wheras linkedlist provide sequential
access. Adding values to arraylist is slow
-->What is the difference b/w Iterator and ListIterator?
 Iterator : Enables you to cycle through a collection in the forward
direction only, for obtaining or removing elements ListIterator : It
extends Iterator, allow bidirectional traversal of list and the
modification of elements

-->HashMap and HashTable
HashMap is unsynchronised and allows null as a key value pair.HashMap
doesn’t guarantee to maintain the order of  key value pairs.Even
HashTable doesnot maintain order.

--> Set and List
 A Set stores elements in an unordered way and does not contain
duplicate elements, whereas a list stores elements in an ordered way
but may contain duplicate
8.Vector and Arraylist.
in array, datatypes of all elements has to be same (like all elements
should be int or float or char).
However, in ArrayList (or Vector class for that matter), you can
insert Objects. eg. First element could be an "int", second element
could be a "float", third could be a "string" or even a "user defined
object".
Vector is synchronized whereas ArrayList is not.Both implement list
interface.Vector is used mostly in multithreading environment and
default size of vector is 10 where arraylist as no default size.

-->String buffer , builder and tokenizer
StringBuffer is designed to be thread-safe and all public methods in
StringBuffer are synchronized. StringBuilder does not handle
thread-safety issue and none of its methods is synchronized..
StringBuilder has better performance than StringBuffer under most
circumstances. Use the new StringBuilder wherever possible. The
StringBuffer class is used to implement a buffer of characters that
may be modified as well as grow and shrink as needed to accommodate
updates, whereas the String class is read-only and the contents of a
String cannot be modified. String class objects are immutable (ie.
read only). When a change is made to a string, a new object is created
and the old one is disused. This causes extraneous garbage collection
if string modifier methods are used too often. The String Buffer or
String Builder class should be used instead of String objects in these
cases.
If string is mutable , java class load uses string to load class , so
load of java.io.writer may lead to open another class.for secut=rity
purpoase string is made immutable.as it is immutable it is shared in
multithreading.

--> Servlets?
A servlet is a small program that runs on a server. A Servlet is a
Java class in Java EE that conforms to the Java Servlet API, a
protocol by which a Java class may respond to HTTP requests. use a
servlet to add dynamic content to a Web server using the Java
platform. Servlet is an object that receives a request and generates a
response based on that request. The basic servlet package defines Java
objects to represent servlet requests and responses.
Init(),service(),destroy();

--> Applets ?
An applet is a small Internet-based program written in Java, a
programming language for the Web, which can be downloaded by any
computer. The applet is also able to run in HTML. The applet is
usually embedded in an HTML page on a Web site and can be executed
from within a browser.

--> Applets and Servlets
Applet is client side program and Servlet is Server side.Applets can
run under any web server their execution is dependent on Client as
they require JRE Whereas Servlets do not require any thing specific at
client side as they require java enabled web/application Applet
extends the Functionality of the Browser whereas Servlet Extends the
Functionality of the Server.Applet runs at client side where as
servlets run at server side.Unlike applets however servlets have no
graphical user interface

-->JVM?
JVM is a platform-independent execution environment that converts
Java bytecode into machine language and executes it.

-->Synchronization?
Synchronization is best use with the Multi-Threading in Java,
Synchronization is the capability to control the access of multiple
threads to share resources. Without synchronization it is possible for
one thread to modify a shared object while another thread is in the
process of using or updating that object's value.This often leads to
an error.

-->Serialization?
serialization is used to persist Java objects to a file, database,
network, process or any other system. Serialization flattens objects
into an ordered, or serialized stream of bytes. The ordered stream of
bytes can then be read at a later time, or in another environment, to
recreate the original objects. Transient variables cannot be
serialized.

-->Abstract class and Interface?
Abstract class is a class which contain one or more abstract methods,
which has to be implemented by sub classes. An abstract class can
contain no abstract methods also i.e. abstract class may contain
concrete methods. A Java Interface can contain only method
declarations and public static final constants and doesn't contain
their implementation. The classes which implement the Interface must
provide the method definition for all the methods present. All
variables in an Interface are by default - public static final while
an abstract class can have instance variables.

18.Public , Private and Protected access modifiers?
public access modifier :Fields, methods and constructors declared
public (least restrictive) within a public class are visible to any
class in the Java program, whether these classes are in the same
package or in another package.
private access modifier: The private (most restrictive) fields or
methods cannot be used for classes and Interfaces. It also cannot be
used for fields and methods within an interface. Fields, methods or
constructors declared private are strictly controlled, which means
they cannot be accesses by anywhere outside the enclosing class. A
standard design strategy is to make all fields private and provide
public getter methods for them.
protected access modifier: The protected fields or methods cannot be
used for classes and Interfaces. It also cannot be used for fields and
methods within an interface. Fields, methods and constructors declared
protected in a superclass can be accessed only by subclasses in other
packages. Classes in the same package can also access protected
fields, methods and constructors as well, even if they are not a
subclass of the protected member’s class.
Checked Exceptions are those exceptions which should be explicitly
handled by the calling method. Unhandled checked exceptions results in
compilation error.

Unchecked Exceptions are those which occur at runtime and need not be
explicitly handled. RuntimeException and it's subclasses, Error and
it's subclasses fall under unchecked exceptions.

-->What is the difference between an Interface and an Abstract class?
	An abstract class can have instance methods that implement a
default behavior. An Interface can only declare constants and instance
methods, but cannot implement default behavior and all methods are
implicitly abstract. An interface has all public members and no
implementation. An abstract class is a class which may have the usual
flavors of class members (private, protected, etc.), but has some
abstract methods.
.
 	


-->	What is the purpose of garbage collection in Java, and when is it used?
	The purpose of garbage collection is to identify and discard
objects that are no longer needed by a program so that their resources
can be reclaimed and reused. A Java object is subject to garbage
collection when it becomes unreachable to the program in which it is
used.
 	


-->	Describe synchronization in respect to multithreading.
	With respect to multithreading, synchronization is the capability
to control the access of multiple threads to shared resources. Without
synchonization, it is possible for one thread to modify a shared
variable while another thread is in the process of using or updating
same shared variable. This usually leads to significant errors.
 	


-->Explain different way of using thread?
	The thread could be implemented by using runnable interface or by
inheriting from the Thread class. The former is more advantageous,
'cause when you are going for multiple inheritance..the only interface
can help.
 	


-->	What are pass by reference and passby value?
	Pass By Reference means the passing the address itself rather than
passing the value. Passby Value means passing a copy of the value to
be passed.
 	


-->	What is HashMap and Map?
	Map is Interface and Hashmap is class that implements that.
 	


-->	Difference between HashMap and HashTable?
	The HashMap class is roughly equivalent to Hashtable, except that
it is unsynchronized and permits nulls. (HashMap allows null values as
key and value whereas Hashtable doesnt allow). HashMap does not
guarantee that the order of the map will remain constant over time.
HashMap is unsynchronized and Hashtable is synchronized.
 	


-->	Difference between Vector and ArrayList?
	Vector is synchronized whereas arraylist is not.
 	




-->	What is the difference between a constructor and a method?
	A constructor is a member function of a class that is used to
create objects of that class. It has the same name as the class
itself, has no return type, and is invoked using the new operator.
A method is an ordinary member function of a class. It has its own
name, a return type (which may be void), and is invoked using the dot
operator.
 	


-->What is an Iterator?
	Some of the collection classes provide traversal of their contents
via a java.util.Iterator interface. This interface allows you to walk
through a collection of objects, operating on each object in turn.
Remember when using Iterators that they contain a snapshot of the
collection at the time the Iterator was obtained; generally it is not
advisable to modify the collection itself while traversing an
Iterator.
 	


-->	State the significance of public, private, protected, default
modifiers both singly and in combination and state the effect of
package relationships on declared items qualified by these modifiers.
	public : Public class is visible in other packages, field is
visible everywhere (class must be public too)
private : Private variables or methods may be used only by an instance
of the same class that declares the variable or method, A private
feature may only be accessed by the class that owns the feature.
protected : Is available to all classes in the same package and also
available to all subclasses of the class that owns the protected
feature.This access is provided even to subclasses that reside in a
different package from the class that owns the protected feature.
default :What you get by default ie, without any access modifier (ie,
public private or protected).It means that it is visible to all within
a particular package.
 	


-->	What is an abstract class?
	Abstract class must be extended/subclassed (to be useful). It
serves as a template. A class that is abstract may not be instantiated
(ie, you may not call its constructor), abstract class may contain
static data. Any class with an abstract method is automatically
abstract itself, and must be declared as such.
A class may be declared abstract even if it has no abstract methods.
This prevents it from being instantiated.
 	


-->	What is static in java?
	Static means one per class, not one for each object no matter how
many instance of a class might exist. This means that you can use them
without creating an instance of a class.Static methods are implicitly
final, because overriding is done based on the type of the object, and
static methods are attached to a class, not an object. A static method
in a superclass can be shadowed by another static method in a
subclass, as long as the original method was not declared final.
However, you can't override a static method with a nonstatic method.
In other words, you can't change a static method into an instance
method in a subclass..Static method is called at time of
onitialization before new operator.Static block executes before
constrctor also.
 	


-->What is final?
	A final class can't be extended ie., final class may not be
subclassed. A final method can't be overridden when its class is
inherited. You can't change value of a final variable (is a constant).
The ServletConfig interface is implemeneted by the servlet engine in
order to pass configuration information to a servlet. The server
passes an object that implements the ServletConfig interface to the
servlet's init() method.
The ServletContext interface provides informaion to servlets regarding
the enviornment in which they are running. It also provides standard
way for servlets to write events to a log file.
ServletContext: Defines a set of methods that a servlet uses to
communicate with its servlet container, for example, to get the MIME
type of a file, dispatch requests, or write to a log file.The
ServletContext object is contained within the ServletConfig object,
which the Web server provides the servlet when the servlet is
initialized

ServletConfig: The object created after a servlet is instantiated and
its default constructor is read. It is created to pass initialization
information to the servlet.

-->Polymorphism?
Means ability to appear in many forms. Ability of a reference
variable to change accordingly what the object instance it is holding.
This allows multiple objects of different subclasses to be treated as
objects of a single super class, while automatically selecting the
proper methods to apply to a particular object based on the subclass
it belongs to.Method overriding is example of runtime polymorphism.

-->Super Keyword?
The super is java keyword. As the name suggest super is used to
access the members of the super class.It is used for two purposes in
java.
 The first use of keyword super is to access the hidden data variables
of the super class hidden by the sub class.
e.g. Suppose class A is the super class that has two instance
variables as  int a and float b. class B is the subclass that also
contains its own data members named a and b. then we can access the
super class (class A) variables a and b inside the subclass class B
just by calling the following command.
super.member;
Here member can either be an instance variable or a method. This form
of super most useful to handle situations where the local members of a
subclass hides the members of a super class having the same name.
super in java is to call super class constructor in the subclass. This
functionality can be achieved just by using the following command.
super(param-list);

-->Encapsulation?
Hiding the objects data and  members withing in the class from
modification by external components and making it available to methods
of that class.Which can be achievied by access modifiers.


-->Reflections?
It allows an executing Java program to examine or introspect upon
itself, and manipulate internal properties of the program. For
example, it's possible for a Java class to obtain the names of all its
members and display them. Reflection uses special kind of java class:
Class. The object of the Class type can hold all the information of
the class and have getter methods to extract this information.
Reflections are used to examine or modify the runtime behavior of
applications running in the Java virtual machine.

-->Design by Contract?
This helps programmer to know well about the functions what they do ,
pre and post conditions to apply not to get any errors.It specifies
obligations between calling and called methods.

-->Assertions in java?
Assertions are statements that tells you your program is correct
before it executes by a Boolean variable.They ensures program validity
by catching exceptions.With Assertions Design by contract technique is
achieved.

-->Pass by reference and Pass by value?
Pass by Reference means the passing the address itself rather than
passing the value and pass by value means passing a copy of the value
as an argument. Pass by value in java means passing a copy of the
value to be passed. Pass by reference in java means the passing the
address itself. In Java the arguments are always passed by value. Java
only supports pass by value. With Java objects, the object reference
itself is passed by value and so both the original reference and
parameter copy both refer to the same Java object. Java primitives too
are passed by value.

--> AWT in Java?
Abstract Window Toolkit , the standard API for providing a graphical
user interface (GUI) for a Java program. The AWT provides a
well-designed object-oriented interface to low-level services and
resources like getting input frm mouse or keyboard and sending
response to program. Typical components include such items as buttons,
scrollbars, and text fields. Components allow the user to interact
with the program and provide the user with visual feedback about the
state of the program. In the AWT, all user interface components are
instances of class Component or one of its subtypes



42. Validators in struts2? http://www.roseindia.net/struts/struts2/validations/
There are two possible ways to provide validation in the Struts2
application – programmatically and declaratively.
To provide validation programmatically, an action needs to
implement the Validateable interface. This has one method,
which should contain the validations:
void validate();
To report validation problems back to the user, your action needs
to implement the ValidationAware interface. This is a more
complex interface, providing methods to add validation errors,
determine whether there are currently validation errors, etc.
If possible, your action can extend the ActionSupport class,
which provides a default implementation for both these
interfaces. Programmatic validations should only be used when
the validations are extremely complex. A better solution for
validation is to provide them declaratively.
Each action that requires declarative validations will need either
Annotations on the action class, or a corresponding XML file. For the action
MyAction, the file would be named “MyAction-validation.xml”,
and be in the same package as the action. The interceptor stack
that processes the action will also need to include the
“validation” (responsible for performing the validation) and
“workflow” (responsible for redirecting the user back to the
“input” result if a validation failure occurred) interceptors.
Stacks that contain these interceptors are the
“validationWorkflowStack”, paramsPrepareParamsStack ,
“defaultStack” and “completeStack”.
Here is an example of the validation file:
<!DOCTYPE validators PUBLIC
"-//OpenSymphony Group//XWork Validator 1.0.2//EN"
"http://www.opensymphony.com/xwork/xwork-validator-
1.0.2.dtd">
<validators>
<field name="count">
<field-validator type="int" short circuit="true">
<param name="min">1</param>
<param name="max">100</param>
<message key="invalid.count">
Value must be between ${min} and${max}
</message>
</field-validator>
</field>
<field name="name">
<field-validator type="requiredstring">
<message>You must enter a name.</message>
</field-validator>
</field>
<validator type="expression"short-circuit="true">
<param name="expression">
email.equals(email2)
</param>
<message>Email not the same as email2</message>
</validator>
</validators>

A couple of things to note from this example:
-->Each field can have one or more “field-validator” nodes
-->Each fields validators are executed in the order they are
defined
-->Each field validator has a “short-circuit” attribute; if this
is true and the validation fails, all further validations are
skipped and a failed result returned for the field
-->The message node can include a “key” attribute which
looks up the message to display to the user from a
message bundle; the value of the node is then used if no
message bundle key exists
-->Validator configuration information (such as min and
max) as well as values from the value stack can be used
in the validation message by placing the value between
the tokens “${“ and “}”
-->Validators can have a scope of either “field” or
“expression”; expression
Int ,  requiredStrring, Double, Date, email, StringLengh,
FieldExpression validators .
The validation rules for strts2 application can be specified:
Per Action class: ActionName-validation.xml
Per Action alias: ActionName-alias-validation.xml
Inheritance hierarchy and interfaces are implemented by Action class.
The XWork searches up the inheritance tree of the action to find
default validations for parent classes of the action and interfaces
implemented.
Using Java 5 annotations.
Will specify the validation message to be displayed for particular
property when expected validation failes in validation.xml file. Where
name of the field will be the name of the property to be validated.
VALIDATION.XML
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE validators PUBLIC
      "-//OpenSymphony Group//XWork Validator 1.0.2//EN"
      "http://www.opensymphony.com/xwork/xwork-validator-1.0.2.dtd">
      VALIDATION.XML
<validators>

  <field name="userinput">
    <field-validator type="int">
      <param name="min">10</param>
      <param name="max">80</param>
      <message>Number needs to between ${min} and ${max} </message>
    </field-validator>
  </field>

</validators>
If the action specified in jsp leads to failure(returns error without
success) then particular validation message will be displayed.
STRUTS.XML
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE struts PUBLIC
    "-//Apache Software Foundation//DTD Struts Configuration 2.0//EN"
    "http://struts.apache.org/dtds/struts-2.0.dtd">

<struts>
    <!-- Rose India Struts 2 Tutorials -->
    <constant name="struts.enable.DynamicMethodInvocation" value="false" />
    <constant name="struts.devMode" value="true" />

    <package name="roseindia" namespace="/roseindia" extends="struts-default">

    <!-- Add actions here -->

    <!-- int validation -->

        <action name="intValidation" class="net.roseindia.NumAction">
      <result name="input">/pages/intInputForm.jsp</result>
      <result name="error">/pages/intInputForm.jsp</result>
            <result>/pages/intSuccess.jsp</result>
        </action>

         <!-- Add actions here -->
		 
Get Connection fron JNDI 
--------------------------
There is class called DbUtil to create DataSource object and then with that object create connection using JNDI name(Java Naming Directory Interface)
public class DbUtil {
    public DbUtil() {
    }
    //Setup connection using JNDI name
    public static Connection getConnectionSource() {
        Connection connection = null;
        try {
            InitialContext initialContext = new InitialContext();
            DataSource ds = 
                (DataSource)initialContext.lookup("javcomp/env/jdbc/cgp");
            connection = ds.getConnection();
        } catch (Exception ex) {
            ex.printStackTrace();
            System.out.println("Error while Creating connection");
        }
        return connection;
    }}

After creating connection just using that class in database layer import dbutil class  and create connection object and create connection with that object,
after creating connection

public class CustomTestLookUpDAO {
  cst = 
con.prepareCall("{call pkg_master_s.prc_get_account(?, ?, ?, ?, ?, ?, ?)}");
            cst.setString(1, accountMasterBean$.getAccountNo());
            cst.setString(2, accountMasterBean$.getAccountDescription());
            cst.setLong(3, employeeId$);
            cst.registerOutParameter(4, OracleTypes.CURSOR);
            cst.registerOutParameter(5, OracleTypes.VARCHAR);
            cst.registerOutParameter(6, OracleTypes.VARCHAR);
            cst.registerOutParameter(7, OracleTypes.VARCHAR);
            cst.execute();
 rs = (ResultSet)cst.getObject(4);
            while (rs.next()) {
                AccountMasterBean accountMasterBean = 
                    new AccountMasterBean(rs.getString("ACCOUNT_NUMBER"), 
                                          rs.getString("ACCOUNT_DESCRIPTION"), 
                                          rs.getString("ACCOUNT_TYPE"), CostingConstants.STATUS_FLAG_NORMAL, 
                                          rs.getInt("ACCOUNT_ID"), CostingConstants.MSG_NO);
                accountMasterBean.setAccTypeDesc(rs.getString("account_type_description"));
                list.add(accountMasterBean);
            }
            return list;
}

---------------------------------------------
->Static variables are loaded at runtime
-->Calling stored procedure using hibernate
Query query = session.createSQLQuery(
"CALL GetStocks(:stockCode)")
.addEntity(Stock.class)
.setParameter("stockCode", "7277");
 
List result = query.list();
for(int i=0; i<result.size(); i++){
Stock stock = (Stock)result.get(i);
System.out.println(stock.getStockCode());
}


        Query q = session.createSQLQuery(" { call changesalary(?,?) }");
        -->setInteger(0,100);  // first parameter, index starts with 0
        -->setInteger(1,4000); // secon parameter
        -->executeUpdate();

--> We can declare method inside declaration tag but not in scriptlet tag of JSP and it will be created outside service method when compiled

-->Struts 1 Actions are not thread safe only one action object is created for every request of tht action ,but in struts2 for each request an action object is created. Struts1 action needs to extend abstract base class to have implementation whereas struts2 actions need not be extend action class

UNCHECKED EXCEPTIONS:Runtime exceptions
ArithmeticException
ArrayIndexOutOfBoundsException
ClassCastException
IndexOutOfBoundsException
IllegalStateException
NullPointerException
SecurityException

 
CHECKED EXCEPTIONS:compile time exceptions will generate compile time exception if not cought or not declared using throws keyword

ClassNotFoundException :
A ClassNotFoundException is thrown when the reported class is not found by the ClassLoader. This typically means that the class is missing from the CLASSPATH. It could also mean that the class in question is trying to be loaded from another class which was loaded in a parent classloader and hence the class from the child classloader is not visible. This is sometimes the case when working in more complex environments like an App Server (WebSphere is infamous for such classloader issues).

CloneNotSupportedException
IllegalAccessException
InstantiationException
InterruptedException
NoSuchFieldException
NoSuchMethodException
 
 
NoClassDefFoundError is a linkage error basically. It occurs when you try and instantiate an object (statically with "new") and it's not found when it was during compilation
 
 
I am not that much aware of those technologies because I did not work previously on it, and I have a capability to learn myself those technologies its not a problem for me

Runtime exceptions
The java.lang package defines the following standard runtime exception classes:

ArithmeticException

This exception is thrown to indicate an exceptional arithmetic condition, such as integer division by zero.

ArrayIndexOutOfBoundsException
This exception is thrown when an out-of-range index is detected by an array object. An out-of-range index occurs when the index is less than zero or greater than or equal to the size of the array.

ArrayStoreException
This exception is thrown when there is an attempt to store a value in an array element that is incompatible with the type of the array.

ClassCastException
This exception is thrown when there is an attempt to cast a reference to an object to an inappropriate type.

IllegalArgumentException
This exception is thrown to indicate that an illegal argument has been passed to a method.

IllegalMonitorStateException
This exception is thrown when an object's wait(), notify(), or notifyAll() method is called from a thread that does not own the object's monitor.

IllegalStateException
This exception is thrown to indicate that a method has been invoked when the run-time environment is in an inappropriate state for the requested operation. This exception is new in Java 1.1.

IllegalThreadStateException
This exception is thrown to indicate an attempt to perform an operation on a thread that is not legal for the thread's current state, such as attempting to resume a dead thread.

IndexOutOfBoundsException
The appropriate subclass of this exception (i.e., ArrayIndexOutOfBoundsException or StringIndexOutOfBoundsException) is thrown when an array or string index is out of bounds.

NegativeArraySizeException
This exception is thrown in response to an attempt to create an array with a negative size.

NullPointerException
This exception is thrown when there is an attempt to access an object through a null object reference. This can occur when there is an attempt to access an instance variable or call a method through a null object or when there is an attempt to subscript an array with a null object.

NumberFormatException
This exception is thrown to indicate that an attempt to parse numeric information in a string has failed.

RuntimeException
The appropriate subclass of this exception is thrown in response to a runtime error detected at the virtual machine level. Because these exceptions are so common, methods that can throw objects that are instances of RuntimeException or one of its subclasses are not required to declare that fact in their throws clauses.

SecurityException
This exception is thrown in response to an attempt to perform an operation that violates the security policy implemented by the installed SecurityManager object.

StringIndexOutOfBoundsException
This exception is thrown when a String or StringBuffer object detects an out-of-range index. An out-of-range index occurs when the index is less than zero or greater than or equal to the length of the string.

Other exceptions
The java.lang package defines the following standard exception classes that are not runtime exceptions:

ClassNotFoundException

This exception is thrown to indicate that a class that is to be loaded cannot be found.

CloneNotSupportedException
This exception is thrown when the clone() method has been called for an object that does not implement the Cloneable interface and thus cannot be cloned.

Exception
The appropriate subclass of this exception is thrown in response to an error detected at the virtual machine level. If a program defines its own exception classes, they should be subclasses of the Exception class.

IllegalAccessException
This exception is thrown when a program tries to dynamically load a class (i.e., uses the forName() method of the Class class, or the findSystemClass() or the loadClass() method of the ClassLoader class) and the currently executing method does not have access to the specified class because it is in another package and not public. This exception is also thrown when a program tries to create an instance of a class (i.e., uses the newInstance() method of the Class class) that does not have a zero-argument constructor accessible to the caller.

InstantiationException
This exception is thrown in response to an attempt to instantiate an abstract class or an interface using the newInstance() method of the Class class.

InterruptedException
This exception is thrown to signal that a thread that is sleeping, waiting, or otherwise paused has been interrupted by another thread.

NoSuchFieldException
This exception is thrown when a specified variable cannot be found. This exception is new in Java 1.1.

NoSuchMethodException
This exception is thrown when a specified method cannot be found.
--> Difference between application server and web server?
		A Web server exclusively handles HTTP requests, whereas an application server serves business logic to application programs
	through any number of protocols and can return enterprise applications also.Tomcat is Web server and Jboss is Application Server.Services provided by enterprise software(application) are typically business-oriented tools such as online shopping and online payment processing, interactive product catalogue, automated billing systems.
-->Can we include servlet into a java project?
Yes, but inorder to run servlet we need web container which provides methods of life cycle of servlet.If  we include a servlet in java project it can compile servlet but it will not run.

-->Can we call servlet life cycle methods?
Yes we can call them, among those init() and destroy are called by servlet container we override them by calling those methods 

-->Can we call destroy() from init()?
Yes, we can call destroy method from init method without any worry. Destroy method will be called up as calling any other method. Request shall still be process afterwards through service method(doGet, doPost etc). Because calling destroy method doesnt mean the killing the servlet instance. Calling the init, service and destroy method is in the specification of servlet lifecycle. So we can not alter those specification through outside. Once the servlet container thinks the servlet is of no use at some time(at the server shutdown) the container surely will be calling up the destroy method prior to destroy the servlet instance.
 

-->Static methods cant be overrided
-->we can not call non static method from static method in a class
--> we cant give static to abstract method
-->cannt overiride abtract method and make static
-->static method can be overridden by static method only.
-->SuperClass cl = new SubClass();  -------this is fine
-->difference between enumeration and iterator,iterator has additionl method remove()
Vector v=new Vector();   
v.add(1);v.add(2);v.add(3);
 Enumeration enum;   
        Iterator iter;   
enum=v.elements();   
        iter=v.iterator();   
while(iter.hasNext()){   
            element=iter.next();   
        }  
while(enum.hasMoreElements()){   
            element=enum.nextElement();   
        }   
		
-->HttpServlet is an abstract class which extends GenericServlet and implements java.io.Serializable interface. -> GenericServlet supports only service() method does not contain doGet() and doPost() methods.

-->Inorder to get pagination
SELECT outer.*   FROM (SELECT ROWNUM rn, inner.* FROM (  SELECT e.* FROM employee e              ORDER BY hiredate) inner) outer WHERE outer.rn >= 5 AND outer.rn <= 10 
-->JVM is platform dependent,The JVM must be platform dependent to allow your Java to run on the specific platform(converts byte code into binary executable of particular platfrm)
 
-->Serialization is the process where an object internal state is transformed into stream of bytes, as static variables are class memebers they cant be serialized.
	import java.io.*;   
	  
	class SpecialSerial implements Serializable {   
	    volatile int x = 14;   
	    transient int y = 2;   
	    static int z = 9;   
       
	    public static void main (String[] args) throws Exception {   
	        SpecialSerial obj = new SpecialSerial();   
          
	        obj.x = 1;   
	        obj.y = 2;   
	        obj.z = 3;   
			ObjectOutputStream objOut = new ObjectOutputStream(new FileOutputStream("SpecialSerial.obj"));   
	        objOut.writeObject(obj);   
	           
	        ObjectInputStream objIn = new ObjectInputStream(new FileInputStream("SpecialSerial.obj"));   
	        obj = (SpecialSerial)objIn.readObject();   
	           
	        System.out.println(obj.x + " " + obj.y + " " + obj.z);   
	    }   
	}    
	
Thread.yield() in multithreading
--------------------------------
	yield() is supposed to do is make the currently running thread go back to runnable to allow other threads of the same priority to get their turn.
	
	
t.join() in multithreading environment
--------------------------------------
Thread lets one thread “join onto the end” of another thread. If you have a thread B that can’t do its work until another thread A has completed its work, then you want thread B to “join” thread A. This means that thread B will not become runnable until A has finished (and entered the dead state).

Thread t = new Thread();
t.start();
t.join();


// Takes a list o Dog objects
      List<Dog> list = new ArrayList<Dog>();

      list.add(new Dog("Shaggy",3));
      list.add(new Dog("Lacy",2));
      list.add(new Dog("Roger",10));
      list.add(new Dog("Tommy",4));
      list.add(new Dog("Tammy",1));
	  
Collections.sort(list);// Sorts the array list using comparator
 // Overriding the compareTo method
   public int compareTo(Dog d){
      return (this.name).compareTo(d.name);
   }Lacy, Roger, Shaggy, Tammy, Tommy,

   
 // Sorts the array list using comparator
  Collections.sort(list, new Dog());
    // Overriding the compare method to sort the age 
   public int compare(Dog d, Dog d1){
      return d1.age - d.age;
   }Tammy  : 1, Lacy  : 2, Shaggy  : 3, Tommy  : 4, Roger  : 10, 
   
   
   
   TO configure JNDI
   ----------------------
   Configur Resource XML tag in context.xml of tomcat/conf
   <Resource
    name="jdbc/UsersDB"
    auth="Container"
    type="javax.sql.DataSource"
    maxActive="100"
    maxIdle="30"
    maxWait="10000"
    driverClassName="com.mysql.jdbc.Driver"
    url="jdbc:mysql://localhost:3306/usersDB"
    username="root"
    password="secret"
    />
	
	Then refer that Resource in web.xml
	------------------------------------
		<resource-ref>
		<description>DB Connection</description>
		<res-ref-name>jdbc/UsersDB</res-ref-name>
		<res-type>javax.sql.DataSource</res-type>
		<res-auth>Container</res-auth>
		</resource-ref>
	
	DAO
	---
		Context initContext = new InitialContext();
		Context envContext = (Context) initContext.lookup("java:comp/env");
		DataSource ds = (DataSource) envContext.lookup("jdbc/UsersDB");
		Connection conn = ds.getConnection();
		
		
Hibernate HQL
-------------
Query query = session.createQuery("from Stock where stockCode = :code ");
query.setParameter("code", "7277");
List list = query.list();

update/insert/delete
------------------------
Query query = session.createQuery("delete Stock where stockCode = '7277'");
int result = query.executeUpdate();


Store Objects into JNDI
-------------------------
--> create intialcontext
	java.util.Hashtable environment =new java.util.Hashtable(); 
environment.put(Context.INITIAL_CONTEXT_FACTORY, icf); 
environment.put(Context.PROVIDER_URL, url); 
Context ctx = new InitialContext(environment );

store object with binding
	ctx.bind(entryName, object);
retrieve object
		object = ctx.lookup(entryName);

	
******************************************************************************************************************************************************************************************************************************************************************************************************************************************************************************************************************************************************************************************************************************************************************
  Contract btwn Hashcode and equals
  ---------------------------------
  In hashCode() it says: If two objects are equal according to the equals(Object) method, then calling the hashCode method on each of the two objects must produce the same integer result. If you only override equals() and not hashCode() your class violates this contract.
  if without overriding euals and inserting duplicate keys we may end up getting duplicate key data in hashmap
  
  Comparator design pattern
  -------------------------
  It is Behavioral design pattern, follows strategy design pattern .
  
  Singleton Classess cannot be extended has it has private constructor in it .
  
  ArrayList vs Linked List
  -------------------------
  For Random access ArrayList is faster
  Deletion in Linkedlist is faster then ArrayList.Because ArrayList has to empty the slot and rearrange whole array whereas in LinkedList need to change some references
  Adding element at end ArrayList is faster where as in middle LinkedList is faster
  
  Error vs UncheeckedExceptions
  -------------------------------
  Errors extends Throwable Class which cannt be recovered by programming
  UncheckedExceptions can be recovered through programming and extends RunTimeExceptions class
  
  --- Static methods cant be overridden as thease are linked to class.
  
  --- Final methods cant be overriden in sub class
  
  --- set @rownum=0;
		select @rownum := @rownum+1, entity_id from b_entity limit 10 offset 1;
		
 --- select max(Emp_Sal) 
		from Employee a
		where 1 = ( select count(*) 
         from Employee b
         where b.Emp_Sal > a.Emp_Sal)
replace 1 with N-1(max number u want)

 ---
   BeanFactory instantiate bean when you call getBean() method while ApplicationContext instantiate Singleton bean when container is started,  It doesn't wait for getBean() to be called. 
   
   ---
   Hibernate save() or persist() difference
   ----------------------------------------
       If generator class is assigned there is no difference in save() and persist() as we assign primary key value.(long s = session.save(k);)
	   If generator class is increment Save() will store data and return primary key value whereas Persist will not return any value.If now ro found it returns nullpointer exception
	   
	session.load()
	--------------
	It will always return a “proxy” (Hibernate term) without hitting the database. In Hibernate, proxy is an object with the given identifier value, its properties are not initialized yet, it just look like a temporary fake object.
	If no row found , it will throws an ObjectNotFoundException.
   
   session.get()
   -------------
	It always hit the database and return the real object, an object that represent the database row, not proxy.
	If no row found , it return null.
	
-->@Entity(name="USER_DETAILS) at is given at top of class level to identify model POJO Persistent class to say hibernate to treat it as a Entity Class
   in above USER_DETAILS is table name hatever class name is
-->@Id
Private int Id; -- is given to primary key property to save as primary key . Given on top of fields

--> @Column(name="column_name")
     Private String userName; to set column name in table .This has to be given at property level not to gtters and setters
  
--> Annotations can be specified on top of fields or getters .If it getters then vale is taken from getters.

--> @Table(name="user_details)
 also creates table
 
 -->@Entity
     @Table(name="user_details")
	 public class UserDeails{}

-->@Transient tells hibernate to ignore tht property to save into table

-->@Temporal(TemporalType.DATE or TemporalType.Time)
private Date joinedDate  -- this will save only date or time elase if we wont give temporal annotation it save date with time upto milliseconds

-->@Lob
private String description -- is a large object of characters. If we ont use Lob then datatypes of column will be varchar(255)

-->@Id @GeneratedValue  --defsult is auto
   private int Id;  to have generator from sequence of table maintained by hibernate

   
-->-->@Id @GeneratedValue(Strategy=GenerationType.IDENTITY or GenerationType.SEQUENCE or GenerationType.TABLE or GenerationType.AUTO)
   private int Id;
   
   IDENTITY will help to generate autoIncriment which we set for primary key
   
   SEQUENCE is for orcale where we create sequence for primary key value
   
   AUTO - either identity column, sequence or table depending on the underlying DB PK is generated.
-->
	@Entity
	@Table(name="user_detaisls)
	public class userDetails{
	--
	--
	@Embeddable
	public class Address{
	}
	This will store Address data into same row of user_details table having columns of Address fields
	
	@Table(name="user_details)
	public class userDetails{
	--
	--
	@Embedded
	@AttributeOverrides({
	 @AttributeOverride(name="stree",column=@column(name="HOME_STREET_NAME")),
	 @AttributeOverride(name="city",column=@column(name="HOME_CITY_NAME"))
	})
	private Address homeaddress;
	@Embedded
	private Address officeAddress;
	
	if embeddedObjects id is used as primary key then use @EmbeddedId annotation 

	-->
	
--> Annotation for Embedding multiple Addresss for one user just like one to many

--> Composite primery key in hibernate
<composite-id>
<key-property name="productId" column="pid"  />
<key-property name="proName" column="pname" length="10" />
</composite-id>

@ElementCollection
@JoinTable(name="user_address")
private Set<Address> listAddress = new HashSet<>();
	
	without JoinTable join table is created as user_details_listAddress
we can specify customised names of columns as
@JoinTable(name="user_address",
joinColumns=@JoinColumn(name="user_id")
)
private List<Address> addList = new ArrayList<>();

If not mentioned join column name will be autogenerated
-->By default annotation configuration of hibernate fetching is LAZY for eager fetching need to specify (fetch=FetchType.EAGER) 

--> OneToOne Annotations
private class userd{
--
--
@OneToOne@JoinColumn(name="some_id")
private Object obj_id;

}

private List<Vehicle> vehcle = new ArrayList<>();
}
	
--> Make entity cacheable by
    @Entity
	@Cacheable
	@Cache(usage=CacheConcurrencyStrategy.READONLY)
	@Table(name="user_detaisls)
	public class userDetails{
	--
	}
	
	and provide properties ture in cfg.xml and add cache jars example ehcache-core-2.4.2.jar jar

--> Hibernate Dialect used to generate appropriate sql wrt Database Connection

--> Both update() and merge() methods in hibernate are used to convert the object which is in detached state into persistence state.  But there is little difference.  Let us see which method will be used in what situation.

SessionFactory factory = cfg.buildSessionFactory();
Session session1 = factory.openSession();

Student s1 = null;
Object o = session1.get(Student.class, new Integer(101));
s1 = (Student)o;
session1.close();

s1.setMarks(97);

sion session2 = factory.openSession();
Student s2 = null;
Object o1 = session2.get(Student.class, new Integer(101));
s2 = (Student)o1;
Transaction tx=session2.beginTransaction();

session2.merge(s1);

--> save and persist
        save will return primary key value where persist will not return any primary key value


Hibernate Second Level Cache
-----------------------------
<cache usage="read-only" /> -- in hbm file 
ceate ehcache.xml
	-------------
	<?xml version="1.0"?>  
	<ehcache>  	  
		<defaultCache   
		maxElementsInMemory="100"   
		eternal="true"/>	  
	</ehcache>  
	
--> Hibernate integration in Springs
	Spring app

<property name="cache.provider_class">org.hibernate.cache.EhCacheProvider</property>  
 <property name="hibernate.cache.use_second_level_cache">true</property>        -- cfg.xml file
 
 for query cache
 <property name="hibernate.cache.use_query_cache">true</property> 
 and at time ofquerying
 Query q = session.createQuery("---");
 q.setcacheable(true); wherever we use same query
 
 
 --sql = Insert into table(id,name) values(:id,:name);
 namedParameterJdbcTemplate uses SqlParameterSource namedParameters = new MapSqlParameterSource("id", value).addValue("name", value).addValue....;
 namedParameterJdbcTemplate.update(sql,namedParameters)
 
 namedParameterJdbcTemplate is used to avoid query parameters(? placeholders) in sql;
 
 
 -->
 Table per class hierarchy --  all data stored in one table with descriminator column for differentation
 -------------------------
 @Entity  
@Table(name = "employee101")  
@Inheritance(strategy=InheritanceType.SINGLE_TABLE)  
@DiscriminatorColumn(name="type",discriminatorType=DiscriminatorType.STRING)  
@DiscriminatorValue(value="employee")  
  
public class Employee {  
@Id  
@GeneratedValue(strategy=GenerationType.AUTO)  
      
@Column(name = "id")  
private int id;  

}

import javax.persistence.*;  
  
@Entity  
@DiscriminatorValue("regularemployee")  
public class Regular_Employee extends Employee{  
      
@Column(name="salary")    
private float salary;  
  
@Column(name="bonus")     
private int bonus;  
  
//setters and getters  
}  


Table per Concrete Class -- all data stored seperatekly in different tables coping concrete table data to sub class table data
-------------------------
@Entity  
@Table(name = "employee102")  
@Inheritance(strategy = InheritanceType.TABLE_PER_CLASS)  
  
public class Employee {  
@Id  
@GeneratedValue(strategy=GenerationType.AUTO)  
      
@Column(name = "id")  
private int id;  
  
@Column(name = "name")  
private String name;  
  
//setters and getters  
}  

@Entity  
@Table(name="regularemployee102")  
@AttributeOverrides({  
    @AttributeOverride(name="id", column=@Column(name="id")),  
    @AttributeOverride(name="name", column=@Column(name="name"))  
})  
public class Regular_Employee extends Employee{  
      
@Column(name="salary")    
private float salary;  
  
@Column(name="bonus")     
private int bonus;  
  
//setters and getters  
}  

Table per Sub Class -- All data stored seperately with foreign key of concrete class data stored in subclass table
---------------------
@Entity  
@Table(name = "employee103")  
@Inheritance(strategy=InheritanceType.JOINED)  
  
public class Employee {  
@Id  
@GeneratedValue(strategy=GenerationType.AUTO)  
      
@Column(name = "id")  
private int id;  
  
@Column(name = "name")  
private String name;  
  
//setters and getters  
}  

@Entity  
@Table(name="regularemployee103")  
@PrimaryKeyJoinColumn(name="ID")  
public class Regular_Employee extends Employee{  
      
@Column(name="salary")    
private float salary;  
  
@Column(name="bonus")     
private int bonus;  
  
//setters and getters  
}  


 
 -- we can go for simpleJdbcTemplate to avoid using different jdbctemplate and namedParameterJdbcTemplate
-- we can extend SimpleJDBCDaoSupport in daoimpl inorder to get jdbctemplate created in tht class

public class daoimpl extends SimpleJDBCDaoSupport{
	public in getData(){
		String sql = ....
		thios.getJDBCTemplate().queryForInt(sql);
	}

}

-- In Spring JDBC RowMapper is used to mapRow of resultset to Object
-- rowMapper is also used to process each row of resultset

public List<Obj> getAllObjs(){
	return jdbcTemplate.query("select * from tab",new objMapper());
}
  
  private static final class objMapper() implements RowMapper<Object>{
		@Override
		Public Circle mapRow(ResultSet rs,int rowNum){
			Object obj = new Objecty();
			obj.setId(rs.getInt(1));
			obj.setName(rs.getString(2));
			return obj
		}
  }
  
  -- resultsetextractor is also used to process each row of resultset
          extracts resultset and assign to object
		
		public List<Employee> getAllEmployees(){  
			return template.query("select * from employee",new ResultSetExtractor<List<Employee>>(){  
			@Override  
			public List<Employee> extractData(ResultSet rs) throws SQLException,  
					DataAccessException {  
      
				List<Employee> list=new ArrayList<Employee>();  
				while(rs.next()){  
				Employee e=new Employee();  
				e.setId(rs.getInt(1));  
				e.setName(rs.getString(2));  
				e.setSalary(rs.getInt(3));  
				list.add(e);  
				}  
				return list;  
			}  
    });  
  }  
  
  -- rowCallBackHandler is also used to process each row of resultset
	
 public static void main(String[] args) {
    
    /**
     * Initialize context and get the JdbcTemplate
     */
    ApplicationContext appContext = new ClassPathXmlApplicationContext("applicationContext.xml");
    DataSource dataSource = (DataSource) appContext.getBean("dataSource");
    JdbcTemplate template = new JdbcTemplate(dataSource);

    CustomRowCallbackHandler handler = new CustomRowCallbackHandler();
    template.query("select * from USER", handler);
    System.out.println("Names : " + handler.getUserNames());
  }

}

//RowCallbackHandler is stateful
	class CustomRowCallbackHandler implements RowCallbackHandler {
	  
	  private StringBuilder sb = new StringBuilder();
	  
	  @Override
	  public void processRow(ResultSet rs) throws SQLException {
		if (sb.length() != 0) {
		  sb.append(", ");
		}
		
		sb.append(rs.getString("NAME"));
	  }
	  
	  public String getUserNames() {
		return sb.toString();
	  }
	}


****************************************************************************************************************************************************************************************
Spring MVC
-------------
What is Spring MVC framework?

The Spring web MVC framework provides model-view-controller architecture and ready components that can be used to develop flexible and loosely coupled web applications. The MVC pattern results in separating the different aspects of the application (input logic, business logic, and UI logic), while providing a loose coupling between model, view and controller parts of application. Spring framework provides lots of advantages over other MVC frameworks e.g.

Clear separation of roles – controller, validator, command object, form object, model object, DispatcherServlet, handler mapping, view resolver, etc. Each role can be fulfilled by a specialized object.
Powerful and straightforward configuration of both framework and application classes as JavaBeans.
Reusable business code – no need for duplication. You can use existing business objects as command or form objects instead of mirroring them in order to extend a particular framework base class.
Customizable binding and validation
Customizable handler mapping and view resolution
Customizable locale and theme resolution
A JSP form tag library, introduced in Spring 2.0, that makes writing forms in JSP pages much easier. etc.

What is DispatcherServlet and ContextLoaderListener?

Spring’s web MVC framework is, like many other web MVC frameworks, request-driven, designed around a central Servlet that handles all the HTTP requests and responses. Spring’s DispatcherServlet however, does more than just that. It is completely integrated with the Spring IoC container so it allows you to use every feature that Spring has.

After receiving an HTTP request, DispatcherServlet consults the HandlerMapping (configuration files) to call the appropriate Controller. The Controller takes the request and calls the appropriate service methods and set model data and then returns view name to the DispatcherServlet. The DispatcherServlet will take help from ViewResolver to pickup the defined view for the request. Once view is finalized, The DispatcherServlet passes the model data to the view which is finally rendered on the browser.

<web-app>
  <display-name>Archetype Created Web Application</display-name>
   
  <servlet>
        <servlet-name>spring</servlet-name>
            <servlet-class>
                org.springframework.web.servlet.DispatcherServlet
            </servlet-class>
        <load-on-startup>1</load-on-startup>
    </servlet>
 
    <servlet-mapping>
        <servlet-name>spring</servlet-name>
        <url-pattern>/</url-pattern>
    </servlet-mapping>
     
</web-app>
By default, DispatcherServlet loads its configuration file using <servlet_name>-servlet.xml. E.g. with above web.xml file, DispatcherServlet will try to find spring-servlet.xml file in classpath.

ContextLoaderListener reads the spring configuration file (with value given against “contextConfigLocation” in web.xml), parse it and loads the beans defined in that config file. e.g.

<servlet>
    <servlet-name>spring</servlet-name>
    <servlet-class>
        org.springframework.web.servlet.DispatcherServlet
    </servlet-class>
     
    <init-param>
        <param-name>contextConfigLocation</param-name>
        <param-value>/WEB-INF/applicationContext.xml</param-value>
    </init-param>
     
    <load-on-startup>1</load-on-startup>
</servlet>

What is the front controller class of Spring MVC?

A front controller is defined as “a controller which handles all requests for a Web Application.” DispatcherServlet (actually a servlet) is the front controller in Spring MVC that intercepts every request and then dispatches/forwards requests to an appropriate controller.

When a web request is sent to a Spring MVC application, dispatcher servlet first receives the request. Then it organizes the different components configured in Spring’s web application context (e.g. actual request handler controller and view resolvers) or annotations present in the controller itself, all needed to handle the request.


How to use Java based configuration?

To configure java based MVC application, first add required dependencies.

<!-- Spring MVC support -->
          
<dependency>
    <groupId>org.springframework</groupId>
    <artifactId>spring-webmvc</artifactId>
    <version>4.1.4.RELEASE</version>
</dependency>
 
<dependency>
    <groupId>org.springframework</groupId>
    <artifactId>spring-web</artifactId>
    <version>4.1.4.RELEASE</version>
</dependency>
  
<!-- Tag libs support for view layer -->
  
<dependency>
    <groupId>javax.servlet</groupId>
    <artifactId>jstl</artifactId>
    <version>1.2</version>
    <scope>runtime</scope>
</dependency>
  
<dependency>
    <groupId>taglibs</groupId>
    <artifactId>standard</artifactId>
    <version>1.1.2</version>
    <scope>runtime</scope>
</dependency>
Now add DispatcherServlet entry in web.xml file so that all incoming requests come though DispatcherServlet only.

<servlet>
    <servlet-name>spring</servlet-name>
        <servlet-class>
            org.springframework.web.servlet.DispatcherServlet
        </servlet-class>
    <load-on-startup>1</load-on-startup>
</servlet>
 
<servlet-mapping>
    <servlet-name>spring</servlet-name>
    <url-pattern>/</url-pattern>
</servlet-mapping>
Now add below entries in spring configuration file.

<beans>
    <!-- Scan all classes in this path for spring specific annotations -->
    <context:component-scan base-package="com.howtodoinjava.demo" />
  
    <bean class="org.springframework.web.servlet.mvc.annotation.DefaultAnnotationHandlerMapping" />
    <bean class="org.springframework.web.servlet.mvc.annotation.AnnotationMethodHandlerAdapter" />
     
    <!-- Vierw resolver configuration -->
    <bean class="org.springframework.web.servlet.view.InternalResourceViewResolver">
        <property name="prefix" value="/WEB-INF/views/" />
        <property name="suffix" value=".jsp" />
    </bean>
  
</beans>
Add controller code.

@Controller
@RequestMapping("/employee-module")
public class EmployeeController
{
    @Autowired
    EmployeeManager manager;
  
    @RequestMapping(value = "/getAllEmployees", method = RequestMethod.GET)
    public String getAllEmployees(Model model)
    {
        model.addAttribute("employees", manager.getAllEmployees());
        return "employeesListDisplay";
    }
}
Additionally you should add manager and dao layer classes as well. Finally you add the jsp file to display the view.

I will suggest to read above linked tutorial for complete understanding.

Read More : Spring MVC Hello World Example

How can we use Spring to create Restful Web Service returning JSON response?

For adding JSON support to your spring application, you will need to add Jackson dependency in first step.

<!-- Jackson JSON Processor -->
<dependency>
    <groupId>com.fasterxml.jackson.core</groupId>
    <artifactId>jackson-databind</artifactId>
    <version>2.4.1</version>
</dependency>
Now you are ready to return JSON response from your MVC controller. All you have to do is return JAXB annotated object from method and use @ResponseBody annotation on this return type.

@Controller
public class EmployeeRESTController
{
    @RequestMapping(value = "/employees")
    public @ResponseBody EmployeeListVO getAllEmployees()
    {
        EmployeeListVO employees = new EmployeeListVO();
        //Add employees
        return employees;
    }
}
Alternatively, you can use @RestController annotation in place of @Controller annotation. This will remove the need to using @ResponseBody.

@RestController = @Controller + @ResponseBody
So you can write the above controller as below.

@RestController
public class EmployeeRESTController
{
    @RequestMapping(value = "/employees")
    public EmployeeListVO getAllEmployees()
    {
        EmployeeListVO employees = new EmployeeListVO();
        //Add employees
        return employees;
    }
}
Read More : Spring REST Hello World JSON Example

Can we have multiple Spring configuration files?

YES. You can have multiple spring context files. There are two ways to make spring read and configure them.

a) Specify all files in web.xml file using contextConfigLocation init parameter.

<servlet>
        <servlet-name>spring</servlet-name>
        <servlet-class>
            org.springframework.web.servlet.DispatcherServlet
        </servlet-class>
        <init-param>
            <param-name>contextConfigLocation</param-name>
            <param-value>
                WEB-INF/spring-dao-hibernate.xml,
                WEB-INF/spring-services.xml,
                WEB-INF/spring-security.xml
            </param-value>
        </init-param>
        <load-on-startup>1</load-on-startup>
    </servlet>
 
    <servlet-mapping>
        <servlet-name>spring</servlet-name>
        <url-pattern>/</url-pattern>
    </servlet-mapping>
b) OR, you can import them into existing configuration file you have already configured.

<beans>
    <import resource="spring-dao-hibernate.xml"/>
    <import resource="spring-services.xml"/>
    <import resource="spring-security.xml"/>
     
    ... //Other configuration stuff
 
</beans>

Difference between <context:annotation-config> vs <context:component-scan>?

1) First big difference between both tags is that <context:annotation-config> is used to activate applied annotations in already registered beans in application context. Note that it simply does not matter whether bean was registered by which mechanism e.g. using <context:component-scan> or it was defined in application-context.xml file itself.

2) Second difference is driven from first difference itself. It registers the beans defined in config file into context + it also scans the annotations inside beans and activate them. So <context:component-scan> does what <context:annotation-config> does, but additionally it scan the packages and register the beans in application context.

<context:annotation-config> = Scanning and activating annotations in “already registered beans”.
<context:component-scan> = Bean Registration + Scanning and activating annotations

Read More : Difference between annotation-config and component-scan

Difference between @Component, @Controller, @Repository & @Service annotations?

1) The @Component annotation marks a java class as a bean so the component-scanning mechanism of spring can pick it up and pull it into the application context. To use this annotation, apply it over class as below:

@Component
public class EmployeeDAOImpl implements EmployeeDAO {
    ...
}
2) The @Repository annotation is a specialization of the @Component annotation with similar use and functionality. In addition to importing the DAOs into the DI container, it also makes the unchecked exceptions (thrown from DAO methods) eligible for translation into Spring DataAccessException.

3) The @Service annotation is also a specialization of the component annotation. It doesn’t currently provide any additional behavior over the @Component annotation, but it’s a good idea to use @Service over @Component in service-layer classes because it specifies intent better.

4) @Controller annotation marks a class as a Spring Web MVC controller. It too is a @Component specialization, so beans marked with it are automatically imported into the DI container. When you add the @Controller annotation to a class, you can use another annotation i.e. @RequestMapping; to map URLs to instance methods of a class.

Read More : @Component, @Repository, @Service and @Controller Annotations?

What does the ViewResolver class?

ViewResolver is an interface to be implemented by objects that can resolve views by name. There are plenty of ways using which you can resolve view names. These ways are supported by various in-built implementations of this interface. Most commonly used implementation is InternalResourceViewResolver class. It defines prefix and suffix properties to resolve the view component.

<bean class="org.springframework.web.servlet.view.InternalResourceViewResolver">
    <property name="prefix" value="/WEB-INF/views/" />
    <property name="suffix" value=".jsp" />
</bean>
So with above view resolver configuration, if controller method return “login” string, then the “/WEB-INF/views/login.jsp” file will be searched and rendered.


What is a MultipartResolver and when its used?

Spring comes with MultipartResolver to handle file upload in web application. There are two concrete implementations included in Spring:

CommonsMultipartResolver for Jakarta Commons FileUpload
StandardServletMultipartResolver for Servlet 3.0 Part API
To define an implementation, create a bean with the id “multipartResolver” in a DispatcherServlet’s application context. Such a resolver gets applied to all requests handled by that DispatcherServlet.

If a DispatcherServlet detects a multipart request, it will resolve it via the configured MultipartResolver and pass on a wrapped HttpServletRequest. Controllers can then cast their given request to the MultipartHttpServletRequest interface, which permits access to any MultipartFiles.


How to upload file in Spring MVC Application?

Let’s say we are going to use CommonsMultipartResolver which uses the Apache commons upload library to handle the file upload in a form. So you will need to add the commons-fileupload.jar and commons-io.jar dependencies.

<!-- Apache Commons Upload -->
<dependency>
    <groupId>commons-fileupload</groupId>
    <artifactId>commons-fileupload</artifactId>
    <version>1.2.2</version>
</dependency>
 
<!-- Apache Commons Upload -->
<dependency>
    <groupId>commons-io</groupId>
    <artifactId>commons-io</artifactId>
    <version>1.3.2</version>
</dependency>
The following declaration needs to be made in the application context file to enable the MultipartResolver (along with including necessary jar file in the application):

<bean id="multipartResolver" class="org.springframework.web.multipart.commons.CommonsMultipartResolver">
    <!-- one of the properties available; the maximum file size in bytes -->
    <property name="maxUploadSize" value="100000"/>
</bean>
Now create model class FileUploadForm which will hold the multipart data submitted from HTML form.

import org.springframework.web.multipart.MultipartFile;
 
public class FileUploadForm 
{
    private MultipartFile file;
 
    public MultipartFile getFile() {
        return file;
    }
 
    public void setFile(MultipartFile file) {
        this.file = file;
    }
}
Now create FileUploadController class which will actually handle the upload logic.

import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.ModelAttribute;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestMethod;
import org.springframework.web.multipart.MultipartFile;
import com.howtodoinjava.form.FileUploadForm;
 
@Controller
public class FileUploadController 
{
    @RequestMapping(value = "/upload", method = RequestMethod.POST)
    public String save(@ModelAttribute("uploadForm") FileUploadForm uploadForm, Model map) {
 
        MultipartFile multipartFile = uploadForm.getFile();
 
        String fileName = "default.txt";
 
        if (multipartFile != null) {
            fileName = multipartFile.getOriginalFilename();
        }
         
        //read and store the file as you like
 
        map.addAttribute("files", fileName);
        return "file_upload_success";
    }
}
The upload JSP file looks like this:

<%@ taglib prefix="form" uri="http://www.springframework.org/tags/form"%>
<html>
<body>
    <h2>Spring MVC file upload example</h2>
    <form:form method="post" action="save.html" modelAttribute="uploadForm" enctype="multipart/form-data">
        Please select a file to upload : <input type="file" name="file" />
        <input type="submit" value="upload" />
        <span><form:errors path="file" cssClass="error" /></span>
    </form:form>
</body>
</html>

How does Spring MVC provide validation support?

Spring supports validations primarily into two ways.

Using JSR-303 Annotations and any reference implementation e.g. Hibernate Validator
Using custom implementation of org.springframework.validation.Validator interface
In next question, you see an example about how to use validation support in spring MVC application.


How to validate form data in Spring Web MVC Framework?

Spring MVC supports validation by means of a validator object that implements the Validator interface. You need to create a class and implement Validator interface. In this custom validator class, you use utility methods such as rejectIfEmptyOrWhitespace() and rejectIfEmpty() in the ValidationUtils class to validate the required form fields.

@Component
public class EmployeeValidator implements Validator
{
    public boolean supports(Class clazz) {
        return EmployeeVO.class.isAssignableFrom(clazz);
    }
  
    public void validate(Object target, Errors errors)
    {
        ValidationUtils.rejectIfEmptyOrWhitespace(errors, "firstName", "error.firstName", "First name is required.");
        ValidationUtils.rejectIfEmptyOrWhitespace(errors, "lastName", "error.lastName", "Last name is required.");
        ValidationUtils.rejectIfEmptyOrWhitespace(errors, "email", "error.email", "Email is required.");
    }
}
If any of form fields is empty, these methods will create a field error and bind it to the field. The second argument of these methods is the property name, while the third and fourth are the error code and default error message.

To activate this custom validator as a spring managed bean, you need to do one of following things:

1) Add @Component annotation to EmployeeValidator class and activate annotation scanning on the package containing such declarations.

<context:component-scan base-package="com.howtodoinjava.demo" />
2) Alternatively, you can register the validator class bean directly in context file.

<bean id="employeeValidator" class="com.howtodoinjava.demo.validator.EmployeeValidator" />
Read More : Spring MVC Custom Validator and JSR-303 Annotations Examples

What is Spring MVC Interceptor and how to use it?

As you know about servlet filters that they can pre-handle and post-handle every web request they serve — before and after it’s handled by that servlet. In the similar way, you can use HandlerInterceptor interface in your spring mvc application to pre-handle and post-handle web requests that are handled by Spring MVC controllers. These handlers are mostly used to manipulate the model attributes returned/submitted they are passed to the views/controllers.

A handler interceptor can be registered for particular URL mappings, so it only intercepts requests mapped to certain URLs. Each handler interceptor must implement the HandlerInterceptor interface, which contains three callback methods for you to implement: preHandle(), postHandle() and afterCompletion().

Problem with HandlerInterceptor interface is that your new class will have to implement all three methods irrespective of whether it is needed or not. To avoid overriding, you can use HandlerInterceptorAdapter class. This class implements HandlerInterceptor and provide default blank implementations.

Read More : Spring MVC Interceptor Example

How to handle exceptions in Spring MVC Framework?

In a Spring MVC application, you can register one or more exception resolver beans in the web application context to resolve uncaught exceptions. These beans have to implement the HandlerExceptionResolver interface for DispatcherServlet to auto-detect them. Spring MVC comes with a simple exception resolver for you to map each category of exceptions to a view i.e. SimpleMappingExceptionResolver to map each category of exceptions to a view in a configurable way.

Let’s say we have an exception class i.e. AuthException. And we want that everytime this exception is thrown from anywhere into application, we want to show a pre-determined view page /WEB-INF/views/error/authExceptionView.jsp. So the configuration would be.

<bean class="org.springframework.web.servlet.handler.SimpleMappingExceptionResolver">
    <property name="exceptionMappings">
        <props>
            <prop key="com.howtodoinjava.demo.exception.AuthException">
                error/authExceptionView
            </prop>
        </props>
    </property>
    <property name="defaultErrorView" value="error/genericView"/>
</bean>
The “defaultErrorView” property can be configured to show a generic message for all other exceptions which are not configured inside “exceptionMappings” list.

Read More : Spring MVC SimpleMappingExceptionResolver Example

How to achieve localization in Spring MVC applications?

Spring framework is shipped with LocaleResolver to support the internationalization and thus localization as well. To make Spring MVC application supports the internationalization, you will need to register two beans.

1) SessionLocaleResolver : It resolves locales by inspecting a predefined attribute in a user’s session. If the session attribute doesn’t exist, this locale resolver determines the default locale from the accept-language HTTP header.

<bean id="localeResolver" class="org.springframework.web.servlet.i18n.SessionLocaleResolver">
    <property name="defaultLocale" value="en" />
</bean>
2) LocaleChangeInterceptor : This interceptor detects if a special parameter is present in the current HTTP request. The parameter name can be customized with the paramName property of this interceptor. If such a parameter is present in the current request, this interceptor changes the user’s locale according to the parameter value.

<bean id="localeChangeInterceptor" class="org.springframework.web.servlet.i18n.LocaleChangeInterceptor">
    <property name="paramName" value="lang" />
</bean>
 
<!-- Enable the interceptor -->
<bean class="org.springframework.web.servlet.mvc.annotation.DefaultAnnotationHandlerMapping">
    <property name="interceptors">
        <list>
            <ref bean="localeChangeInterceptor" />
        </list>
    </property>
</bean>
Next step is to have each locale specific properties file having texts in that locale specific language e.g. messages.properties and messages_zh_CN.properties etc.

Read More : Spring MVC Localization (i10n) Example

How to get ServletContext and ServletConfig object in a Spring Bean?

Simply implement ServletContextAware and ServletConfigAware interfaces and override below methods.

@Controller
@RequestMapping(value = "/magic")
public class SimpleController implements ServletContextAware, ServletConfigAware {
 
    private ServletContext context;
    private ServletConfig config;
 
    @Override
    public void setServletConfig(final ServletConfig servletConfig) {
        this.config = servletConfig;
 
    }
 
    @Override
    public void setServletContext(final ServletContext servletContext) {
        this.context = servletContext;
    }
     
    //other code
}

How to use Tomcat JNDI DataSource in Spring Web Application?

For using servlet container configured JNDI DataSource, we need to configure it in the spring bean configuration file and then inject it to spring beans as dependencies. Then we can use it with JdbcTemplate to perform database operations.

<bean id="dataSource" class="org.springframework.jndi.JndiObjectFactoryBean">
    <property name="jndiName" value="java:comp/env/jdbc/MySQLDB"/>
</bean>

@ResponseBody
@Controller
@RequestMapping


--> INside web.xml we specify URL pattern tom identify for MVC requests
<servlet>
	<servlet-name>dispatcher</servlet-name>
	<servlet-claas>org.springframework..dispatcherServlet</servlet-class>
	<init-param>
		<param-name>contextConfigLocation</param-name>
		<param-value>/WEB-INF/todo-servlet.xml</param-value>
	</init-param>
	<load-on-startup>...
</servlet>
<servlet-mapping>
	<servlet-name...</...
	<url-pattern>/spring-mvc/*</url-pattern>
</servlet-mapping>
http://localhost:8080/spring-mvc/login

spring-mvc
DispatcherServlet --> Front Controller

@RequestMapping("/login") --> LoginController(Handler)
returns reponce body if provided @ResponseBody
If not provided returns JSP by checking ViewResolver configured in XML file..

-->inside applicationContext.xml file provide VIew Resolver which takes prefix and suffix to the return we provide
<bean class="org.springframework.web.servlet.view.InternalResourceViewResolver">
	<property name="prefix">
		<value>/WEB/INF/views</value>
	</property>
	<property name="suffix">
		<value>.jsp</value>
	</property>
</bean>

In LoginController class
-----------------------
@Controller
public class LoginController{

	@RequestMapping(value="/login",method=RequestMethod.GET/*optional*/)
	public String sayHello(){
		return "login";
	}
	
	@RequestMapping(value="/login",method=RequestMethod.POST)
	public String handleLoginRequest(RequestParam String name,ModelMap model){
	
	      model.put("name",name);
		  
		  return "welcome";
	}
}
View Resolver
login-->/WEB-INF/views/login.jsp

login.jsp-->View

inside view populate data set in model as 
${name}

****************************************************************************************************************************************************************************************
Design Patterns
---------------
Factory Design Pattern(Creational Design Pattern)
------------------------------------------------
An Interface containg methods
	Implemented classes to implement this Interface
	A Factory Class and a method which will get Object of any implemented class based on dynamic parameter	
Use this class Object and method to get Object of any class dynamically by parameter passed.

Factory class to get dynamic object with parameter planType. Here Plan is interface and DomesticPlan,CommercialPlan,InstitutionalPlan are classes implementing interface
class GetPlanFactory{  
      
   //use getPlan method to get object of type Plan   
       public Plan getPlan(String planType){  
            if(planType == null){  
             return null;  
            }  
          if(planType.equalsIgnoreCase("DOMESTICPLAN")) {  
                 return new DomesticPlan();  
               }   
           else if(planType.equalsIgnoreCase("COMMERCIALPLAN")){  
                return new CommercialPlan();  
            }   
          else if(planType.equalsIgnoreCase("INSTITUTIONALPLAN")) {  
                return new InstitutionalPlan();  
          }  
      return null;  
   }  
}//end of GetPlanFactory class. 

Singleton design pattern(Creational design pattern)
---------------------------
Only one instance of the class is crated for entire  application

To create the singleton class, we need to have static member of class, private constructor and static factory method.
implementation is
-->Static member: It gets memory only once because of static, itcontains the instance of the Singleton class.
-->Private constructor: It will prevent to instantiate the Singleton class from outside the class.
-->Static factory method: This provides the global point of access to the Singleton object and returns the instance to the caller.

class A{  
 private static A obj=null;     //new A();//Early, instance will be created at load time  
 private A(){}  
   
 public static A getA(){  
 if(obj == null)
	obj  = new A();
	returnn obj;
  else{
  return obj;  
  }
 }  
  
 public void doSomething(){  
 //write your code  
 }  
}  

ProtoType design Pattern(Creational design pattern)
---------------------------------------------------
Prototype Pattern says that cloning of an existing object instead of creating new one.
interface Prototype {  
  
     public Prototype getClone();  
      
}
class EmployeeRecord implements Prototype{  
      
   private int id;  
   private String name;  
      
   public EmployeeRecord(){  
            System.out.println("   Employee Records of Oracle Corporation ");  
            System.out.println("---------------------------------------------");  
            System.out.println("Eid"+"\t"+"Ename");  
      
}  
  
 public  EmployeeRecord(int id, String name) {  
          
        this();  
        this.id = id;  
        this.name = name;  
    }  
      
  public void showRecord(){  
          
        System.out.println(id+"\t"+name);  
   }  
  
    @Override  
    public Prototype getClone() {  
          
        return new EmployeeRecord(id,name);  
    }  
}//End of EmployeeRecord class.  


Inside Main Method{
	 EmployeeRecord e1=new EmployeeRecord(1,"name");  
          
        e1.showRecord();  
        System.out.println("\n");  
        EmployeeRecord e2=(EmployeeRecord) e1.getClone();  
        e2.showRecord(); 
}

Builder Pattern(Creational Design Pattern)
------------------------------------------
Create a Class for building complexobject based on different search criteria
There will be a builder class which takes input of different search parameters required to build the dto object,those parameters are set and dto is returned back
package com.cte.cs.dto.calendar;

import java.sql.Timestamp;
import java.util.List;
import java.util.Map;

import com.cte.cs.dto.SearchParamBaseDTO;
import com.cte.cs.util.IConstants;

public class EntityTaskSearchParamDTO extends SearchParamBaseDTO {
	
	private long jectdId;
	

	private long jectId;
	private long complianceTaskId;
	private List<Long> complianceTaskIds;
	private long locationId;
	private Timestamp targetDateFrom;
	private Timestamp targetDateTo;
	private Timestamp targetDateCurrent;
	private String targetDateLogicalCondition;
	private List<Integer> statusIdsForInCondtion;
	private List<Integer> statusIdsForNotInCondtion;
	private boolean isTargetDateBetweenCondition;
	private boolean isTargetDateFromCurrentDate;
	private int taskTypeId;
	private boolean isWorkFlowFlag;
	private boolean isDistinctByTaskAndLocationId;
	private boolean isDistinctByTaskId;
	private boolean isTaskPermintionCheck;
	private List<Integer> nextusStateIds;
	private IConstants.registerTaskEnum isRegisterTask=IConstants.registerTaskEnum.NORMAL;	
	private int isIncludeCheckListData;
	private boolean isActiveDataWithNotTOTrackTasks;
	private Map<String,String> mdata;
	private long roleId;
	private int isNewlyAdded;
	
	//getters and setters of all fields
	
	
	public EntityTaskSearchParamDTO(long entityId,long userId,long userRoleId,int dateFormatId,long isActive,long jectdId, long jectId,
			long complianceTaskId, List<Long> complianceTaskIds,
			long locationId, Timestamp targetDateFrom, Timestamp targetDateTo,
			Timestamp targetDateCurrent, String targetDateLogicalCondition,
			List<Integer> statusIdsForInCondtion,
			List<Integer> statusIdsForNotInCondtion,
			boolean isTargetDateBetweenCondition,
			boolean isTargetDateFromCurrentDate, int taskTypeId,
			boolean isWorkFlowFlag, boolean isDistinctByTaskAndLocationId,
			boolean isDistinctByTaskId, boolean isTaskPermintionCheck,
			List<Integer> nextusStateIds, IConstants.registerTaskEnum isRegisterTask) {
		super(entityId,userId,userRoleId,dateFormatId,isActive);
		this.jectdId = jectdId;
		this.jectId = jectId;
		this.complianceTaskId = complianceTaskId;
		this.complianceTaskIds = complianceTaskIds;
		this.locationId = locationId;
		this.targetDateFrom = targetDateFrom;
		this.targetDateTo = targetDateTo;
		this.targetDateCurrent = targetDateCurrent;
		this.targetDateLogicalCondition = targetDateLogicalCondition;
		this.statusIdsForInCondtion = statusIdsForInCondtion;
		this.statusIdsForNotInCondtion = statusIdsForNotInCondtion;
		this.isTargetDateBetweenCondition = isTargetDateBetweenCondition;
		this.isTargetDateFromCurrentDate = isTargetDateFromCurrentDate;
		this.taskTypeId = taskTypeId;
		this.isWorkFlowFlag = isWorkFlowFlag;
		this.isDistinctByTaskAndLocationId = isDistinctByTaskAndLocationId;
		this.isDistinctByTaskId = isDistinctByTaskId;
		this.isTaskPermintionCheck = isTaskPermintionCheck;
		this.nextusStateIds = nextusStateIds;
		this.isRegisterTask = isRegisterTask;
	}
	
	public static class EntityTaskSearchParamBuilder{
		
		private long entityId;
		private long userId;
		private long userRoleId;
		private int dateFormatId;
		private long isActive;
		private long jectdId;
		private long jectId;
		private long complianceTaskId;
		private List<Long> complianceTaskIds;
		private long locationId;
		...................
		....................
		
		
		public EntityTaskSearchParamBuilder withEntityId(long entityId){
			this.entityId=entityId;
			return this;
		}
		public EntityTaskSearchParamBuilder withUserId(long userId){
			this.userId=userId;
			return this;
		}
		public EntityTaskSearchParamBuilder withUserRoleId(long userRoleId){
			this.userRoleId=userRoleId;
			return this;
		}
		...................
		........................
		
		public EntityTaskSearchParamDTO build(){
			return new EntityTaskSearchParamDTO(this.entityId,this.userId,this.userRoleId,this.dateFormatId,this.isActive, this.jectdId,  this.jectId,
					this.complianceTaskId, this.complianceTaskIds,
					this.locationId,  this.targetDateFrom,  this.targetDateTo,
					this.targetDateCurrent,  this.targetDateLogicalCondition,
					this.statusIdsForInCondtion,
					this.statusIdsForNotInCondtion,
					this.isTargetDateBetweenCondition,
					this.isTargetDateFromCurrentDate,  this.taskTypeId,
					this.isWorkFlowFlag,  this.isDistinctByTaskAndLocationId,
					this.isDistinctByTaskId,  this.isTaskPermintionCheck,
					this.nextusStateIds,  this.isRegisterTask);
		}
	}
	
}

Main Class {
	 EntityTaskSearchParamBuilder builder =new EntityTaskSearchParamBuilder()
            .withUserRoleId(Long.parseLong(sessionUserDTO.getUserRoleId()))
            .withEntityId(sessionUserDTO.getEntityID())
            .withDateFormatId(sessionUserDTO.getJurisdictionSpecificDateFormat());
	//set values whioch u want as true ;
	builder.setIsWorkflowFlag(true);
	......
	EntityTaskSearchParamDTO dto = builder.build();
	
	List<Map<String, String>> items= afterLoginCalendarService.getComplianceDataForCalendarListPage(dto); 
}

Adapter design pattern (Structural design pattern)
---------------------------------------------------
-->converts the interface of a class into another interface that a client wants
--> Adapter design makes use of two incompatible classes and interface to provide a common output

An Interace CreditCard
A Class BankDetails
A class BankCustomer extending BankDetailsClass and implementing CreditCard Interface and provides output linking these two inside main class . Inside BankCustomer it takes input of Bank details using BankDetails Class and provides creditcard with help of interface with getCreditCard method which is impklemented in BankCuustomer Class.

Create a CreditCard interface (Target interface).

public interface CreditCard {  
    public void giveBankDetails();  
    public String getCreditCard();  
}// End of the CreditCard interface.  
Step 2

Create a BankDetails class (Adaptee class).

File: BankDetails.java
// This is the adapter class.  
public class BankDetails{  
    private String bankName;  
    private String accHolderName;  
    private long accNumber;  
      
   // getters and setters 
}// End of the BankDetails class.  
Step 3

Create a BankCustomer class (Adapter class).

File: BankCustomer.java
// This is the adapter class  
  
import java.io.BufferedReader;  
import java.io.InputStreamReader;  
public class BankCustomer extends BankDetails implements CreditCard {  
 public void giveBankDetails(){  
  try{  
   BufferedReader br=new BufferedReader(new InputStreamReader(System.in));  
      
   System.out.print("Enter the account holder name :");  
   String customername=br.readLine();  
   System.out.print("\n");  
      
   System.out.print("Enter the account number:");  
   long accno=Long.parseLong(br.readLine());  
   System.out.print("\n");  
      
   System.out.print("Enter the bank name :");  
   String bankname=br.readLine();  
      
   setAccHolderName(customername);  
   setAccNumber(accno);  
   setBankName(bankname);  
   }catch(Exception e){  
        e.printStackTrace();  
   }  
  }  
  @Override  
  public String getCreditCard() {  
   long accno=getAccNumber();  
   String accholdername=getAccHolderName();  
   String bname=getBankName();  
          
   return ("The Account number "+accno+" of "+accholdername+" in "+bname+ "  
                        bank is valid and authenticated for issuing the credit card. ");  
  }  
}//End of the BankCustomer class.  
Step 4

Create a AdapterPatternDemo class (client class).

File: AdapterPatternDemo.java
//This is the client class.  
public class AdapterPatternDemo {  
 public static void main(String args[]){  
  CreditCard targetInterface=new BankCustomer();  
  targetInterface.giveBankDetails();  
  System.out.print(targetInterface.getCreditCard());  
 }   
}//End of the BankCustomer class.  

Decorator design pattern(structuaral design pattern)
----------------------------------------------------
We go this when we want to add or remove properties dynamically to an object

Example A car interface
	BasicCar implements Car inteface
	
to this basic car we need to add decorations if required

then class DecoraterCar implemetns Car

SportasCar extends DecoratorCar

LuxuryCar extends DecoratorCar

have a base class object with some basic properties , we can go with those properties or we can add additional prooperties(decorations) to tht to get a new object
We will have a decorator class with having has a relation of this base class and other classes will extend these decorator class and provide their own properties and we can have base properties as well in this .

public interface Car {

	public void assemble();
}
public class BasicCar implements Car {

	@Override
	public void assemble() {
		System.out.print("Basic Car.");
	}

}

Decorator:
       public class CarDecorator implements Car {

			protected Car car;
			
			public CarDecorator(Car c){
				this.car=c;
			}
			
			@Override
			public void assemble() {
				this.car.assemble();
			}

		}
		
public class SportsCar extends CarDecorator {

	public SportsCar(Car c) {
		super(c);
	}

	@Override
	public void assemble(){
		super.assemble();
		System.out.print(" Adding features of Sports Car.");
	}
}

public class LusxuryCar extends CarDecorator {

	public LusxuryCar(Car c) {
		super(c);
	}

	@Override
	public void assemble(){
		super.assemble();
		System.out.print(" Adding features of Lusxury Car.");
	}
}

MAIN PROGRAM{
public class DecoratorPatternTest {

	public static void main(String[] args) {
		Car sportsCar = new SportsCar(new BasicCar());
		sportsCar.assemble();
		System.out.println("\n*****");
		
		Car sportsLuxuryCar = new SportsCar(new LuxuryCar(new BasicCar()));
		sportsLuxuryCar.assemble();
	}

}
}

Strategy design pattern(behavioural design pattern)
-----------------------------------------------------

Implementation logic is based on strategy we provide
class Student{  
	int rollno;  
	String name;  
	int age;  
	Student(int rollno,String name,int age){  
	this.rollno=rollno;  
	this.name=name;  
	this.age=age;  
	}  
}  

class AgeComparator implements Comparator{  
	public int compare(Object o1,Object o2){  
	Student s1=(Student)o1;  
	Student s2=(Student)o2;  
	  
	if(s1.age==s2.age)  
	return 0;  
	else if(s1.age>s2.age)  
	return 1;  
	else  
	return -1;  
	}  
}  


class NameComparator implements Comparator{  
	public int compare(Object o1,Object o2){  
	Student s1=(Student)o1;  
	Student s2=(Student)o2;  
	  
	return s1.name.compareTo(s2.name);  
	}  
}  

MAIN{
	ArrayList al=new ArrayList();  
	al.add(new Student(101,"Vijay",23));  
	al.add(new Student(106,"Ajay",27));  
	al.add(new Student(105,"Jai",21));  
	  
	System.out.println("Sorting by Name...");  
	  
	Collections.sort(al,new NameComparator());  

	  
	Collections.sort(al,new AgeComparator());  
}
different comparator implementation classes are called using strategy of which sorting required

Template design pattern(Behavioural design pattern)
---------------------------------------------------
In this there is abstract class hich defines the order of the way of execution of methods

public abstract class Game {
   abstract void initialize();
   abstract void startPlay();
   abstract void endPlay();

   //template method
   public final void play(){

      //initialize the game
      initialize();

      //start game
      startPlay();

      //end game
      endPlay();
   }
}

public class Cricket extends Game {

   @Override
   void endPlay() {
      System.out.println("Cricket Game Finished!");
   }

   @Override
   void initialize() {
      System.out.println("Cricket Game Initialized! Start playing.");
   }

   @Override
   void startPlay() {
      System.out.println("Cricket Game Started. Enjoy the game!");
   }
}

MAIN{
	 Game game = new Cricket();
      game.play();  // her first initializes then startplay then endplay
}


Transfer Object pattern,Front Controller pattern,Intercepting Filter Pattern,Data Access Object Pattern,MVC Pattern,Singleton pattern,Factory Pattern,Strategy pattern
************************************************************************************************************************************************************************************************************************************************************************************************************************************************************************************************************************************************************************************************************************************************************************
  
  -->Call servlet properties from jsp
  -->Ajaxand Jquery questions
  --> Difference betwwen MVC and MVC2
Iscast dongle,chrome cast

--> class level locking and object level locking -class level means no matter how many objects avaialable only one thread from all object instance can access tht static class whereas in Object level only one thread ofeach instance  can access tht resource, 
-->while serialization is it mandatory to provide serialId if not provided what happens -not mandatory compiler will generate one id if we will not give one but its good to give one has compiler will check tht id before deserializing,
-->added string to different arraylist and == will result true for those comparision YES,
-->how we can avoid class not to serialize - Transient variables and static variables are not serialized,
-->Comparable and comparator using compareTo(this.obj) and compare(ob1,onj2),constructor chaining,without overriding equals keep same object having data same in hashmap, hat is size,
-->String[] {1,3,2,4,5,1,7,5,2) get duplicate elements, 
-->will static overriden what happens if we override will compile - YES static methods are not overriden they stick to class,
-->which is better constructor or setter injection -- might be setter because no need to maintain order of properties
-->how many ways request dispatcher can be invoked and difference-- with request and servletContext

--> we use @Qualifier(<bean id>) inorder to use one of the defined beans in xml for same class
--> user @Resource(name="<bean id") to use one of the implemented class of interface hen autowired

SPRING DEPENDENT TYPES,dependency-check,depends on
Hashtable,linked hasset,treeset
- palindrome
--anagram
-- write a program to identify below patterns
	{}()[]
	{([])}
-- take input from stdin and write program to identify duplicates

Redis implementation
--------------------

--> There is a factory method which gets instance by taking the cacheprovider given in properties file, here we give cache provider as cache_provide="redis" which gets redis object..

inside redis data storage
dev-praneet
	entityDto_be
		dev-praneeth:entityDto_be:
		dev-praneeth:entityDto_be:1000111
		dev-praneeth:entityDto_be:1232234	
	default_entity_bu
		dev-praneeth:default_entity_bu:
		dev-praneeth:default_entity_bu:1000111
		dev-praneeth:default_entity_bu:1232234
Redis Java
-----------

	 String cacheKey=  CsuiteCacheUtils.createKey(CsuiteCacheConstants.COMPANY__COUNTRYID, countryId);
	MAIN{
		CsuiteCacheOperationsFactory.getCacheOperationsInstance().addKeyValue(cacheKey, items);
	}
	
	Inside CsuiteCacheOperations Class to get cache object
	-----------------------------------------------------
	public static CsuiteCacheOperations getCacheOperationsInstance(){
		String provider=CsuiteCommonUtil.getPropertyValue("cache_provider");
		
		if(provider!=null && provider.equalsIgnoreCase(CsuiteCacheProviderEnum.redis.toString())){
			if(redisOperations==null){
				redisOperations=new CsuiteCacheRedisOperations();
			}
			return redisOperations;
		}else {
			if(localOperations==null){
				localOperations=new CsuiteCacheLocalOperations();
			}
			return localOperations;
		}
	}
	
	Inside CsuiteRedisOperations Class
	---------------------------------------
	@Override
	public Long delKeyValue(String... keys) {
		if(CsuiteCacheUtils.isSetEnabled()){
			Jedis jedis=null;
			try {
				 jedis=CsuiteJedisConnectionPool.getJedisObject();
				return jedis.del(keys);
			} catch (Exception e) {
				CTELogger.logStackTrace(classObj, e);
				return 0L;
			}finally{
				CsuiteJedisConnectionPool.returnJedisObject(jedis);
			}
		}else{
			return 0L;
		}
	}
	
	@Override
	public String addKeyValue(String key, String value) {
		if(CsuiteCacheUtils.isSetEnabled()){
			Jedis jedis=null;
			try {
				 jedis=CsuiteJedisConnectionPool.getJedisObject();
				return jedis.set(key, value);// here value is jsonString` of the key
			} catch (Exception e) {
				CTELogger.logStackTrace(classObj, e);
				return CsuiteCacheConstants.PUT_ERROR_RETURN_TYPE;
			}finally{
				CsuiteJedisConnectionPool.returnJedisObject(jedis);
			}
		}else{
			return CsuiteCacheConstants.PUT_NOT_ENABLED_RETURN_TYPE;
		}
	}
	
	@Override
	public <T> Object getValue(String bucketName,Class<T> object, Object... id) {
		if(CsuiteCacheUtils.isGetEnabled()){
			String key = CsuiteCacheUtils.createKey(bucketName, id);
			Jedis jedis=null;
			try {
				long timeInMillis1 = System.currentTimeMillis();
				jedis=CsuiteJedisConnectionPool.getJedisObject();
				String jsonString= jedis.get(key);
				long timeInMillis2 = System.currentTimeMillis();
				 CTELogger.debug(classObj, "Time taken to get value from redis for "+ bucketName +" is : " + (timeInMillis2 - timeInMillis1));
				if(CsuiteCommonUtil.isNotEmpty(jsonString)){
					long timeInMillis3 = System.currentTimeMillis();
					Object object1= CsuiteCommonUtil.convertJSONToObject(jsonString, object);
					long timeInMillis4 = System.currentTimeMillis();
					CTELogger.debug(classObj, "Time taken for json conversion for "+ bucketName +" is : " + (timeInMillis4 - timeInMillis3));
					return object1;
				} else {
					return null;
				}
			} catch (Exception e) {
				CTELogger.logStackTrace(classObj, e);
				return null;
			} finally {
				CsuiteJedisConnectionPool.returnJedisObject(jedis);
			}
		} else {
			return null;
		}
	}
	
-->We can convert JSON to Object and Object to Json as below
	public static <T> Object convertJSONToObject(String jsonString,Class<T> objClass) throws IOException{
    	  
    	  ObjectMapper objectMapper = new ObjectMapper();
    	  objectMapper.setSerializationInclusion(Include.NON_NULL);
    	  try {
    		  return objectMapper.readValue(jsonString, objClass);
		} catch (JsonProcessingException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
			throw e;
		}
    	  
      }
	  
	  public static String convertObjectToJSON(Object dto) throws JsonProcessingException{
    	  
    	  ObjectMapper objectMapper = new ObjectMapper();
    	  DateFormat df = new SimpleDateFormat("yyyy-MM-dd");
    	  objectMapper.setDateFormat(df);
    	  objectMapper.setSerializationInclusion(Include.NON_NULL);
    	  try {
			return objectMapper.writeValueAsString(dto);
		} catch (JsonProcessingException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
			throw e;
		}
    	  
      }

	
	Inside CsuiteJedisConnectionPool class
	--------------------------------------
private static JedisPool pool=null;
	public  static Jedis getJedisObject(){
		if(pool==null){
			InitializeJedisPool(redis_host=10.10.80.27, redis_port=6379, redis_timeout=2000, redis_password=admin123);
		}
		return pool.getResource();
	}
	
Initialize JedisPool Object


	
	public static void InitializeJedisPool(String host,int port,String password,int maxTotal,int timeout){
		 JedisPoolConfig config = new JedisPoolConfig();
		 config.setMaxTotal(maxTotal);
		// config.setTestOnBorrow(true);
		 if(password!=null && password.length()>0){
			 pool = new JedisPool(config, host, port, timeout); 
		 }else{
			 pool = new JedisPool(config, host, port, timeout); 
		 }
			 
	}
	

String jsonString =CsuiteCommonUtil.convertObjectToJSON(value);
jedis=CsuiteJedisConnectionPool.getJedisObject();

Context.xml changes to store sesion inside redis
---------------------------------------------------
 <Valve className="com.orangefunction.tomcat.redissessions.RedisSessionHandlerValve" />
<Manager className="com.orangefunction.tomcat.redissessions.RedisSessionManager"  host="172.17.166.36"  port="6379" database="9"  maxInactiveInterval="60"  password="admin123" connectionPoolMaxTotal="50" />


FLUSHALL to clear Redios cache
*****************************************************************************************************************************************************************************************
