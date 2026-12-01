
## Wrapper Classes
Wrapper classes provide a way to use primitive data types (int, boolean, etc..) as objects.
The table below shows the primitive type and the equivalent wrapper class:

Primitive Data Type	Wrapper Class
byte	Byte
short	Short
int	Integer
long	Long
float	Float
double	Double
boolean	Boolean
char	Character

### Creating Wrapper Objects
To create a wrapper object, use the wrapper class instead of the primitive type. To get the value, you can just print the object:

```java
public class Main {
  public static void main(String[] args) {
    Integer myInt = 5;
    Double myDouble = 5.99;
    Character myChar = 'A';
    System.out.println(myInt);
    System.out.println(myDouble);
    System.out.println(myChar);
  }
}
```

## Generics
(get set banana)
- Generics allow you to write classes, interfaces, and methods that work with different data types, without having to specify the exact type in advance.
- This makes your code more flexible, reusable, and type-safe.

-- Why Use Generics?
  -- Code Reusability: Write one class or method that works with different data types.
  -- Type Safety: Catch type errors at compile time instead of runtime.
  -- Cleaner Code: No need for casting when retrieving objects.
eg :

```java
class Box<T> {
  T value; // T is a placeholder for any data type

  void set(T value) {
    this.value = value;
  }

  T get() {
    return value;
  }
}

public class Main {
  public static void main(String[] args) {
    // Create a Box to hold a String
    Box<String> stringBox = new Box<>();
    stringBox.set("Hello");
    System.out.println("Value: " + stringBox.get());

    // Create a Box to hold an Integer
    Box<Integer> intBox = new Box<>();
    intBox.set(50);
    System.out.println("Value: " + intBox.get());
  }
}
```

T is a generic type parameter. It's like a placeholder for a data type.

When you create a Box<String>, T becomes String.
When you create a Box<Integer>, T becomes Integer.

 Common Type Parameter Symbols

Java developers convention ke hisaab se in letters ka use karte hain:
• T – Type (koi bhi general class/data type)
• E – Element (Collections mein use hota hai, jaise List<E>)
• K – Key (Maps mein, jaise HashMap<K, V>)
• V – Value (Maps mein)
• N – Number

## Annotations

- Are the type of metadata / tags (extra information) that instruct to IDE, Compiler, or framework.

### Why Annotations?

- Compiler Instructions: Compiler ko warnings dikhane ya errors pakadne mein madad karte hain.
- Compile-time / Deployment-time Processing: Tools in tags ko padh kar automatic code ya configuration files generate kar sakte hain.
- Untime Processing: Kuch annotations program chalte waqt (Reflection ke zariye) read kiye jaate hain (jaise Spring mein @RestController ya @Autowired).

### Most Common Built-in Java Annotations


@Override - Batata hai ki child class ka method parent class ke method ko override kar raha hai. Agar method naam mein spelling mistake hui toh compiler turant error dega.

@Deprecated - Mark karta hai ki yeh method ya class purani ho chuki hai aur aage use nahi karni chahiye (IDE is par strikethrough line dikhata hai).

@SuppressWarnings - Compiler ki specific warnings (jaise "unchecked" ya "deprecation") ko chupane ke liye use hota hai.

@FunctionalInterface - Ensure karta hai ki interface mein sirf ek hi abstract method ho (Lambda expressions ke liye).

## Custom annotation
for example if you have a something to mast , example phone number, adhar card, AC number you dont want to show the full so you have to customized it for all 3 times, but when you use custom annotation, you just need to add the annotation and the values will be masked:
eg: using below example we are showing that we can the author of the method 

```java
import java.lang.annotation.*;
import java.lang.reflect.Method;

// 1. Custom Annotation Define Karna
@Retention(RetentionPolicy.RUNTIME) // Runtime par read karne ke liye zaroori
@Target(ElementType.METHOD)         // Yeh sirf methods par lagaya ja sakega
@interface Info {
    String author() default "Unknown"; // Default value ke saath element
    int version() default 1;
}

// 2. Annotation ko Use Karna
class Demo {
    @Info(author = "Rahul", version = 2)
    public void myTask() {
        System.out.println("Task chal raha hai...");
    }
}

// 3. Runtime par Annotation ki Value Read Karna (Reflection se)
public class Main {
    public static void main(String[] args) throws Exception {
        Demo obj = new Demo();
        obj.myTask();

        // Method ka reference lekar uska annotation padhna
        Method method = obj.getClass().getMethod("myTask");
        if (method.isAnnotationPresent(Info.class)) {
            Info info = method.getAnnotation(Info.class);
            System.out.println("Author: " + info.author());
            System.out.println("Version: " + info.version());
        }
    }
}
```

## Regular Expressions

A regular expression is a sequence of characters that forms a search pattern. When you search for data in a text, you can use this search pattern to describe what you are searching for.

A regular expression can be a single character, or a more complicated pattern.


Regular expressions can be used to perform all types of text search and text replace operations.

Java does not have a built-in Regular Expression class, but we can import the java.util.regex package to work with regular expressions. The package includes the following classes:

Pattern Class - Defines a pattern (to be used in a search)
Matcher Class - Used to search for the pattern
PatternSyntaxException Class - Indicates syntax error in a regular expression pattern

```java
import java.util.regex.Matcher;
import java.util.regex.Pattern;

public class Main {
  public static void main(String[] args) {
    Pattern pattern = Pattern.compile("w3schools", Pattern.CASE_INSENSITIVE);
    Matcher matcher = pattern.matcher("Visit W3Schools!");
    boolean matchFound = matcher.find();
    if(matchFound) {
      System.out.println("Match found");
    } else {
      System.out.println("Match not found");
    }
  }
}
// Outputs Match found
```
- the pattern is created using the Pattern.compile() method
- first parameter indicates which pattern is being searched for and the second parameter has a flag to indicates that the search should be case-insensitive. The second parameter is optional.
- The matcher() method is used to search for the pattern in a string.


### Flags
Flags in the compile() method change how the search is performed. Here are a few of them:

Pattern.CASE_INSENSITIVE - The case of letters will be ignored when performing a search.
Pattern.LITERAL - Special characters in the pattern will not have any special meaning and will be treated as ordinary characters when performing a search.
Pattern.UNICODE_CASE - Use it together with the CASE_INSENSITIVE flag to also ignore the case of letters outside of the English alphabet


## Threads
 
- Threads allows a program to operate more efficiently by doing multiple things at the same time.
- Threads can be used to perform complicated tasks in the background without interrupting the main program.

### Creating a Thread
- There are two ways to create a thread. It can be created by extending the Thread class and overriding its run() method:

Eg: Exrending

```java
public class Main extends Thread {
  public void run() {
    System.out.println("This code is running in a thread");
  }
}
```

Eg: Another way to create a thread is to implement the Runnable interface:

```java
public class Main implements Runnable {
  public void run() {
    System.out.println("This code is running in a thread");
  }
}
```

- Running Threads - If the class extends the Thread class, the thread can be run by creating an instance of the class and call its start() method:

```java
public class Main extends Thread {
  public static void main(String[] args) {
    Main thread = new Main();
    thread.start();
    System.out.println("This code is outside of the thread");
  }
  public void run() {
    System.out.println("This code is running in a thread");
  }
}
```

- If the class implements the Runnable interface, the thread can be run by passing an instance of the class to a Thread object's constructor and then calling the thread's start() method:
```java
public class Main implements Runnable {
  public static void main(String[] args) {
    Main obj = new Main();
    Thread thread = new Thread(obj);
    thread.start();
    System.out.println("This code is outside of the thread");
  }
  public void run() {
    System.out.println("This code is running in a thread");
  }
}
```
- Differences between "extending" and "implementing" Threads
The major difference is that when a class extends the Thread class, you cannot extend any other class, but by implementing the Runnable interface, it is possible to extend from another class as well, like: class MyClass extends OtherClass implements Runnable.

## Concurrency Problems
Because threads run at the same time as other parts of the program, there is no way to know in which order the code will run. When the threads and main program are reading and writing the same variables, the values are unpredictable. The problems that result from this are called concurrency problems.

```java
public class Main extends Thread {
  public static int amount = 0;

  public static void main(String[] args) {
    Main thread = new Main();
    thread.start();
    System.out.println(amount);
    amount++;
    System.out.println(amount);
  }

  public void run() {
    amount++;
  }
}
```

To avoid concurrency problems, it is best to share as few attributes between threads as possible. If attributes need to be shared, one possible solution is to use the isAlive() method of the thread to check whether the thread has finished running before using any attributes that the thread can change.
```java
public class Main extends Thread {
  public static int amount = 0;

  public static void main(String[] args) {
    Main thread = new Main();
    thread.start();
    // Wait for the thread to finish
    while(thread.isAlive()) {
      System.out.println("Waiting...");
    }
    // Update amount and print its value
    System.out.println("Main: " + amount);
    amount++;
    System.out.println("Main: " + amount);
  }
  public void run() {
    amount++;
  }
}
```

## Lambda Expressions

A lambda expression is a short block of code that takes in parameters and returns a value.
Lambdas look similar to methods, but they do not need a name, and they can be written right inside a method body.

Syntax:
(parameter1, parameter2) -> {
  // code block
  return result;
}

Basic example
```java
import java.util.ArrayList;
import java.util.function.Consumer;

public class Main {
  public static void main(String[] args) {
    ArrayList<Integer> numbers = new ArrayList<Integer>();
    numbers.add(5);
    numbers.add(9);
    numbers.add(8);
    numbers.add(1);
    
    Consumer<Integer> method = (n) -> { System.out.println(n); };
    numbers.forEach(method);
  }
}
```

## references (::)



## Optional







