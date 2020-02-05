https://javaconceptoftheday.com/java-8-streams-beginners-guide/

From JAVA 8 Collection interface introduced default method streams() to operate streams

Inorder to store group of elements we use Collections 

Inorder to process and filter data from Collection we use Streams

Streams are 2 types
-------------------
Intermediate operations : This operations final output is again a Stream like filter(),map(),sorted(),distinct()

Terminal operations : Final output can be anything like min(),max(),count()  

Pipeline of Streams
-------------------
2 or more intermediate or terminal streams can be operated ona collection to form pipeline of streams .

Stream can be traversed only once.
If we try to traverse again we get "stream has already been operated upon or closed" exception

IntStream.of(new int[] {4, 7, 1, 8, 3, 9, 7}).filter((int i) -> i > 5).distinct().forEach(System.out::println);	//returns sequential order of the stream output

Before Java 8 we use external iteration but in streams we have a internal iteration which is performed using forEach method

We use parallelStream() instead of stream() to process collections parallely

List<String> names = new ArrayList<>();         
names.add("David");         
names.add("Johnson");         
names.add("Samontika");         
names.add("Brijesh");         
names.add("John"); 
//Normal Execution         
names.stream().filter((String name) -> name.length() > 5).skip(2).forEach(System.out::println);         
//Parallel Execution         
names.parallelStream().filter((String name) -> name.length() > 5).skip(2).forEach(System.out::println);
