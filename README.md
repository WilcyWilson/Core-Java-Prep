## Everything about Boolean and boolean in Java
<details>

<summary>
  <h2>Click to reveal.</h2>
</summary>


#### Is boolean a primitive type or an object wrapper?
<details>
  <summary>
    Click to reveal answer.
  </summary>
  
      A primitive data type.
</details>

#### Is Boolean a primitive type or an object wrapper?
<details>
  <summary>
    Click to reveal answer.
  </summary>
  
      An object wrapper class.
</details>


#### Where is a local boolean variable typically stored in memory?
<details>
  <summary>
    Click to reveal answer.
  </summary>

     On the **stack**. If its a local variable inside a method. In the heap if its a class field

<img width="1296" height="336" alt="image" src="https://github.com/user-attachments/assets/4004a05a-abfb-4a3c-b924-3662a79892c7" />
</details>

#### Where is a Boolean object stored in memory?
<details>
  <summary>
    Click to reveal answer.
  </summary>

     On the heap.
</details>

#### What is the default value of a boolean class field?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    false
</details>

#### What is the default value of a Boolean class field?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    null
</details>

#### Can a primitive boolean store a null value?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    No.
</details>

#### Why is Boolean used instead of boolean in Java Collections?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    Java Generics do not support primitive data types.
</details>

#### What is the term for automatically converting a boolean to a Boolean?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    Autoboxing.
</details>

#### What is the term for automatically converting a Boolean to a boolean?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    Unboxing.
</details>

#### Which method does the compiler inject during autoboxing of a boolean?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    Boolean.valueOf()
</details>

#### Which method does the compiler inject during unboxing of a Boolean?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    booleanValue()
</details>

#### What happens at runtime when Java attempts to unbox a null Boolean?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    A NullPointerException is thrown.
</details>

#### Why is boolean preferred over Boolean for high-performance loops?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    To avoid the memory overhead and GC pressure caused by creating wrapper objects.
</details>

#### What is the null-safe way to check if a Boolean variable is true?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    Boolean.TRUE.equals(variable)
</details>

#### How many bits of information does a boolean logically represent?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    1 bit.
</details>

#### Why does Boolean have more memory overhead than boolean?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    It includes an object header in addition to the primitive value.
</details>

#### What is the short-circuit behavior of the && operator?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    It skips the right-hand side if the left-hand side is false.
</details>

#### What is the short-circuit behavior of the || operator?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    It skips the right-hand side if the left-hand side is true.
</details>

#### How does the & operator differ from && when used with booleans?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    & evaluates both sides regardless of the first value (no short-circuiting).
</details>

#### How does the | operator differ from || when used with booleans?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    | evaluates both sides regardless of the first value (no short-circuiting).
</details>

#### What is the result of true ^ true in Java?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    false
</details>

#### Which operator returns true only if the two boolean inputs are different?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    The XOR operator (^).
</details>

#### What is the result of the Logical NOT (!) operator applied to true?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    false
</details>

#### Why should .equals() be used instead of == to compare two Boolean objects?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    == compares memory references, while .equals() compares logical values.
</details>

#### What is the fundamental difference between boolean and Boolean in Java?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    boolean is a primitive data type, while Boolean is an object wrapper class.
</details>

#### What is the default value of a boolean variable when declared as a class field?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    false
</details>

#### What is the default value of a Boolean object reference when declared as a class field?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    null
</details>

#### Why does a Boolean object have higher memory overhead than a boolean primitive?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    It is stored on the heap and includes an object header plus the internal primitive value.
</details>

#### Why can't you store boolean primitives directly in a List or Map?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    Java Generics do not support primitives; they require **object types** like Boolean.
</details>

#### What is the result of attempting to call a method like .toString() on a boolean primitive?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    A **compilation error** (primitives do not have methods).
</details>

#### How does the Java compiler perform autoboxing for a boolean?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    It automatically converts the primitive boolean to a Boolean object using Boolean.valueOf().
</details>

#### How does the Java compiler perform unboxing for a Boolean?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    It extracts the primitive value by automatically calling the booleanValue() method.
</details>

#### What is the "Hidden Danger" of unboxing a Boolean object that is null?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    It throws a NullPointerException (NPE) because the compiler tries to call .booleanValue() on a null reference.
</details>

#### Why is using Boolean in a massive loop for mathematical/logical operations inefficient?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    It causes performance degradation due to constant object creation and increased Garbage Collection pressure.
</details>

#### Why is it dangerous to rely on == when comparing wrapper objects like Integer or Boolean?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    The == operator compares memory references (addresses) rather than logical values.
</details>

#### How can you safely check if a Boolean object is true without risking a NullPointerException?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    Use Boolean.TRUE.equals(yourObject).
</details>

#### How does the short-circuit AND operator (&&) behave if the left operand is false?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    It skips evaluation of the right operand because the overall result is guaranteed to be false.
</details>

#### How does the short-circuit OR operator (||) behave if the left operand is true?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    It skips evaluation of the right operand because the overall result is guaranteed to be true.
</details>

#### In what specific scenario is a short-circuit AND (&&) commonly used to prevent crashes?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    To perform a null check before accessing a member: if (user != null && user.isActive()).
</details>

#### What is the difference between the logical AND (&&) and the bitwise AND (&) when used on booleans?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    && is short-circuiting, while & forces evaluation of both sides regardless of the first result.
</details>

#### What is the logical result of the Exclusive OR (^) operator?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    It returns true only if the two inputs are different (one true, one false).
</details>

#### What is the result of the expression true ^ true in Java?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    false
</details>

#### What does the logical NOT (!) operator do to a boolean value?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    It flips the value (e.g., !true becomes false).
</details>
   
</details>

## Java Access Modifiers and Non-Access Modifiers
<details>
  
<summary>
  <h2>Click to reveal.</h2>
</summary>

#### What is an object header in Java?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    An object header in Java is a small block of metadata stored at the beginning of every object in heap memory. It serves as the runtime identity card for the object, allowing the Java Virtual Machine (JVM) to perform memory management, garbage collection, and synchronization.
</details>

#### In the context of Java memory, where is a static field stored?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    In the Metaspace (part of the class metadata), rather than within individual heap objects.
</details>

#### How many copies of a static field exist if a class has 1,000 instantiated objects?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    Exactly one copy, shared by all instances.
</details>

#### What is the primary limitation of a static method regarding instance members?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    It cannot access instance fields or instance methods because it lacks a this parameter.
</details>

#### Why can a static field be accessed even if no objects of that class have been created?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    Because static members belong to the class itself and are initialized when the class is loaded.
</details>

#### What is the effect of the final keyword on a variable?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    It ensures the variable can be assigned only once; its value becomes a constant.

  <img width="1502" height="666" alt="image" src="https://github.com/user-attachments/assets/6b3bd749-17d5-4b52-9b33-772c8e37946b" />
</details>

#### When must a final instance field be initialized?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    By the end of every constructor execution.

  <img width="1504" height="1010" alt="image" src="https://github.com/user-attachments/assets/ebb8a9fe-ad98-4986-8eb0-de043cb80fe0" />

</details>

#### How does marking a method as final affect the inheritance hierarchy?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    It prevents any subclass from overriding that specific method.

</details>

#### What is the architectural impact of declaring a class as final?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    The class cannot be extended (subclassed), ensuring its behavior cannot be altered through inheritance.

</details>

#### Which class in Java is final to ensure its immutability and security cannot be compromised?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    The java.lang.String class.

</details>

#### In a final class, are the instance fields automatically final?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    No; only the methods are effectively final. The fields must be explicitly marked final to be constant.

</details>

#### What is the scope of a member with default (no modifier) access?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    It is accessible only by classes within the same package.

</details>

#### What is the specific visibility of a protected member?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    It is accessible within the same package and by subclasses in different packages.

  <img width="2106" height="860" alt="image" src="https://github.com/user-attachments/assets/102529fe-639d-4055-b0e2-48f70e5f0795" />


</details>

#### Why is it a best practice to keep instance fields private?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    To maintain encapsulation, allowing internal data representation to change without breaking external code.

</details>

#### What is the role of the java.lang.Object class in Java?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    It is the ultimate ancestor (root) of all classes in the Java hierarchy.

</details>

#### What is required of a concrete subclass that extends an abstract class?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    It must provide implementations for all inherited abstract methods.

  <img width="1852" height="700" alt="image" src="https://github.com/user-attachments/assets/950d37b0-962a-479e-ad71-3ddaf699bfb8" />

</details>

#### How does a sealed class differ from a standard class?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    A sealed class explicitly defines which specific subclasses are permitted to extend it.

  <img width="1678" height="572" alt="image" src="https://github.com/user-attachments/assets/252c56e0-8f4a-48e3-ad8c-8933356fc9c6" />

  <img width="1502" height="1048" alt="image" src="https://github.com/user-attachments/assets/f7d75b47-382b-45a8-a6b8-0bb6afc52090" />

</details>

#### What is the purpose of the non-sealed keyword?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    It allows a permitted subclass of a sealed class to be further extended by any other class.

  <img width="1546" height="1022" alt="image" src="https://github.com/user-attachments/assets/cb5449af-9278-4122-b1fa-b0591fac3dcd" />

  <img width="1248" height="624" alt="image" src="https://github.com/user-attachments/assets/a3d8ded3-bdf9-4ef0-8246-e02a5d02cf97" />

  <img width="1790" height="628" alt="image" src="https://github.com/user-attachments/assets/3ae8fe4e-b361-4461-9438-6dbcc97ab78e" />

  <img width="1342" height="1066" alt="image" src="https://github.com/user-attachments/assets/b47ab7a1-915c-41db-840f-608cd5b58536" />

  <img width="2244" height="848" alt="image" src="https://github.com/user-attachments/assets/97f340b0-eac7-4e81-9c0e-93bb02b4ecd8" />

</details>

#### What is the difference between extends and implements?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    extends is used for class inheritance (IS-A); implements is used to conform to an interface's contract.

</details>

#### What does the volatile keyword guarantee in a multi-threaded environment?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    It ensures that changes to a variable are visible to all threads immediately by preventing local caching.

</details>

#### What is the primary function of the synchronized keyword on a method?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    It ensures mutual exclusion by requiring a thread to acquire the object's intrinsic lock before execution.

</details>

#### How do you prevent a specific field from being included during object serialization?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    By marking the field with the transient keyword.

</details>

#### What does the native keyword indicate about a method's implementation?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    The method is implemented in a platform-dependent language like C or C++ and is defined outside the JVM.

   <img width="1490" height="1084" alt="image" src="https://github.com/user-attachments/assets/d030fe96-fe19-431e-8105-7f6db352ac42" />


</details>

#### Why can native methods like System.setOut modify final fields?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    Native methods can bypass standard Java access control and language-level safety mechanisms. Native methods can modify final fields because they bypass the  compile-time and runtime access checks by operating directly on raw memory. When you call a native method like System.setOut, the operation is executed via native code (usually C or C++). At this native layer, the concepts of Java language modifiers like final or private do not exist.

</details>

#### What is the function of static import?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    It allows access to static members (fields/methods) without qualifying them with their class name.

  <img width="1528" height="1024" alt="image" src="https://github.com/user-attachments/assets/391b8f96-f8b4-496c-be7c-6f5187502c4d" />


</details>

#### In terms of OOP design, why would you make a method final?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    To lock its semantics and ensure subclasses cannot change its fundamental behavior.

</details>

#### What is the core definition of encapsulation in OOP?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    Bundling data (fields) and the methods that operate on that data into a single unit (class).

</details>

#### What Java mechanism is primarily used to implement encapsulation?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    What Java mechanism is primarily used to implement encapsulation?

</details>

#### In the context of encapsulation, what is "Data Hiding"?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    Declaring fields as private to prevent direct external access or modification.

</details>

#### How does encapsulation provide controlled access to private fields?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    Through public getter and setter methods.

</details>

#### How does encapsulation enable data validation during assignment?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    Logic inside a setter method can check for invalid inputs before updating the field.

</details>

#### How does encapsulation improve maintainability when changing internal logic?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    It allows internal implementation changes without breaking external code that relies on the public API.

</details>

#### In an encapsulated BankAccount class, why is the balance field private?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    To ensure the balance is only modified through validated methods like deposit() or withdraw().

</details>

#### Which access modifier is used to hide a field so it is accessible only within its own class?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    private.
</details>

#### What is the primary benefit of making a field private and providing only a getter (no setter)?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    It makes the field read-only to external classes.
</details>

#### Why does encapsulation enhance "Data Security"?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    It prevents unauthorized or accidental corruption of an object's internal state.
</details>

#### What is a static block in Java?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    A block of code marked with the static keyword that initializes class-level members.
</details>

#### What is a static block in Java?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    A block of code marked with the static keyword that initializes class-level members.
    
<img width="1460" height="1188" alt="image" src="https://github.com/user-attachments/assets/ebd8c29e-e9a0-4567-987d-aeb4842fe7fd" />

<img width="1438" height="518" alt="image" src="https://github.com/user-attachments/assets/709f2cef-e444-4466-870a-214c972743d7" />

</details>

#### When exactly does a Java static block execute?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    Automatically, when the class is first loaded into memory by the JVM.
</details>

#### How many times is a static block executed during a class's lifecycle?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    Exactly once.
</details>

#### In what order do a static block and the main method execute?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    The static block executes first.
</details>

#### If a class contains multiple static blocks, in what order are they executed?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    Top-to-bottom, in the exact order they appear in the source code.
</details>

#### Why can a static block NOT access instance variables (non-static fields)?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    Because it executes at class loading, before any object instances (and their this/super contexts) exist.
</details>

#### What is a major advantage of using a static block for field initialization over inline assignment?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    Static blocks allow the use of logic (e.g., loops, conditions) and error handling (try-catch).
</details>

#### Which executes first: a static block or the class constructor?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    The static block (runs at class load, whereas the constructor runs at instantiation).
</details>

#### Where is System.loadLibrary() typically placed to ensure native code is available before class use?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    Inside a static block.
</details>

#### In the initialization sequence of a new object, what is the execution order of the static block, instance initializer, and constructor?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    1. Static block
    2. Instance initializer
    3. Constructor
</details>


#### Why are static blocks useful for environment setup?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    They allow loading properties or configurations before the application logic or main starts.
</details>

</details>

## Java Virtual Machine (JVM)
<details>

<summary>
  <h2>Click to reveal.</h2>
</summary>

#### What tool is used to compile human-readable .java source code into bytecode?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    The javac compiler.
</details>

#### What is the file extension of a file containing Java bytecode?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    .class
</details>

#### What is the primary architectural benefit of Java's bytecode format?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    It is architecture-neutral (portable), allowing the same code to run on any system with a JVM.
</details>

#### Which command-line tool is used to launch the Java Virtual Machine (JVM)?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    The java command.
</details>

#### Which JVM component is responsible for locating and loading .class files into memory?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    Class loaders.
</details>

#### What is the purpose of the Bytecode Verifier during the loading process?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    It ensures the bytecode is safe to run and does not bypass security rules or corrupt memory.
</details>

#### How does a Java Interpreter execute bytecode?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    It translates and executes bytecode one instruction at a time.
</details>

#### What is the main trade-off of using an Interpreter versus a JIT compiler?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    The Interpreter starts the program quickly but is slower for repeated tasks.
</details>

#### In the context of the JVM, what is a hot spot?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    A section of code (like a loop or method) that is executed frequently.
</details>

#### What is the primary function of the Just-in-Time (JIT) Compiler?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    It translates frequently executed bytecode into native machine code for the specific CPU.
</details>

#### What is the goal of Tiered Compilation in modern JVMs?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    To balance startup time and long-term performance using multiple compilers (C1 and C2).
</details>

#### In Tiered Compilation, what is the specific role of the C1 compiler?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    It provides quick initial compilation with simple optimizations.
</details>

#### In Tiered Compilation, what is the specific role of the C2 compiler?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    It performs aggressive, high-level optimizations on the most critical sections of code.
</details>

#### Why is Java generally considered more secure than C or C++ regarding memory?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    The JVM uses a verifier to prevent memory corruption and provides automatic garbage collection.
</details>

</details>

## Java Method Basics
<details>

<summary>
  <h2>Click to reveal.</h2>
</summary>

#### Does the Java programming language ever use "pass by reference"?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    No, Java always uses "pass by value".

  <img width="984" height="988" alt="image" src="https://github.com/user-attachments/assets/7526fbfc-b810-4db7-8c0c-5dff2ce93d70" />
  <img width="674" height="738" alt="image" src="https://github.com/user-attachments/assets/4a85643a-dba6-4740-ad24-57140c0b778c" />


</details>

#### When passing a primitive (e.g., int, double) to a method, what is received by the parameter?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    A copy of the actual numeric or boolean value.
</details>

#### When passing an object to a method, what exactly is copied and passed?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    A copy of the object reference (the memory address).
</details>

#### When passing an object to a method, what exactly is copied and passed?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    A copy of the object reference (the memory address).
</details>

#### Why can a method modify the internal state (fields) of a passed object?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    Because the parameter is a copy of the reference pointing to the same underlying object in memory.
</details>

#### Can a method reassign a caller's original variable to point to a new object?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    No.
</details>

#### What is the effect on the caller's variables after executing a swap(Object a, Object b) method that reassigns its parameters locally?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    The caller's variables remain unchanged.
</details>

#### Why does a swap(a, b) method fail to swap the caller's original object references?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    The method only swaps local copies of the references.
</details>

#### If a method triples an int parameter x (e.g., x = x * 3), what happens to the original variable in the calling method?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    It remains unchanged.
</details>

#### True or False: In Java, "pass by value" means the method receives a copy of the entire object.
<details>
  <summary>
    Click to reveal answer.
  </summary>

    False; it receives a copy of the reference to the object.
</details>

#### How does the behavior of passing a primitive differ from passing an object reference in Java?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    Both pass a copy, but the object reference copy allows access to the original object's state.
</details>

</details>

## Java Nested Class
<details>

<summary>
  <h2>Click to reveal.</h2>
</summary>

#### What is the defining characteristic of a nested class in Java?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    A class that is defined inside another enclosing class.
</details>

#### Can a nested class access private members of its outer enclosing class?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    Yes.
</details>

#### Does an enclosing outer class automatically have direct access to private members of its nested class?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    No (it requires an instance reference of the nested class).
</details>

#### Which access modifiers can be applied to a nested class declared inside an outer class?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    public, protected, private, or package-private (default).
</details>

#### What are the two main categories of nested classes in Java?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    Static nested classes and inner classes (non-static nested classes).
</details>

#### What is the syntax to instantiate a static nested class named StaticNested inside OuterClass?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    OuterClass.StaticNested obj = new OuterClass.StaticNested();
</details>

#### What is the syntax to instantiate a non-static inner class named Inner using an existing outer instance outerObj?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    OuterClass.Inner obj = outerObj.new Inner();
</details>

#### Why can a static nested class NOT directly access instance variables of its outer class?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    Because it is associated with the outer class itself, not with any specific outer instance.
</details>

#### How can a static nested class access a non-static member of its outer class?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    By creating or receiving an explicit object instance of the outer class.
</details>

#### Which outer class members can a non-static inner class directly access?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    Both static and non-static members (including private ones).

   <img width="1488" height="1498" alt="image" src="https://github.com/user-attachments/assets/72ddb94c-69ee-4b6b-81e0-43ea0305f51b" />

</details>

#### What are two specialized types of non-static inner classes in Java?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    Local inner classes and anonymous inner classes.
</details>

#### Why can an object of a non-static inner class NOT exist without an instance of the outer class?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    Because every inner class instance holds an implicit strong reference to an outer class instance.
</details>

#### Does an instance of a static nested class hold an implicit reference to an instance of its outer class?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    No.
</details>

#### If Inner is a static nested class, what is the syntax to call its static method msg() from an external class?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    Outer.Inner.msg();
</details>

#### Can a static nested class contain its own public static void main method?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    Yes.
</details>

#### What determines the visibility of a static nested class to other packages?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    The access modifier (e.g., public, private) used when declaring the nested class.
</details>

#### In the provided code, how does the non-static InnerInnerClass access the static string a from the outermost class?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    Nested classes (at any depth) can directly access static members of their enclosing outer classes.
</details>

#### What is the fundamental requirement to call a non-static method belonging to a static nested class?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    You must first create an instance of that static nested class.
</details>

#### Can an outer class access the private members of its nested classes?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    Yes.
</details>

#### Can a nested class access the private members of its enclosing class?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    Yes.
</details>

#### At what level of scope does Java control private member access for nested structures?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    The top-level class boundary.
</details>

#### How does the Java compiler enable access to private members between nested classes in the bytecode? Old way
<details>
  <summary>
    Click to reveal answer.
  </summary>

    By silently generating synthetic accessor methods (bridge methods).
    Old Java way before Java 11
</details>

#### Before Java 16, what was the restriction on declaring static methods inside non-static inner classes?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    It was prohibited (except for static final constants).
</details>

#### Starting with which Java version can non-static inner classes declare static methods?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    Java 16.
</details>

#### How should a static method of a non-static inner class be called to avoid "misleading" code?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    Using the fully qualified class name (e.g., Outer.Inner.method()).
</details>

#### Why is calling a static method via an object instance (e.g., innerObj.staticMethod()) considered bad practice?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    It incorrectly suggests that the method depends on the instance state rather than the class type.
</details>

#### In the syntax s2.new InnerInnerClass(), what is the purpose of the s2 instance?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    Non-static inner classes require an enclosing instance to be instantiated.
</details>

#### If you declare a static method in a non-static inner class in Java 11, what is the result?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    A compilation error (static members were only allowed in constant variable declarations).
</details>

#### What is the primary difference between a static member class and an inner class?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    An inner class is non-static and holds an implicit reference to an enclosing instance.
</details>

#### What is the syntax for a non-static inner class to explicitly reference its enclosing outer object?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    OuterClass.this
</details>

#### How is a non-static inner class Inner instantiated from an outer instance named outerObj?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    outerObj.new Inner()
</details>

#### Why can retaining a non-static inner class instance cause a memory leak?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    It holds a hidden reference to the outer instance, preventing it from being garbage collected.
</details>

#### What is the implicit modifier for nested records, enums, and interfaces?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    They are automatically static.
</details>

#### What is the restriction for local variables accessed within a local inner class?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    The variables must be effectively final (assigned only once).
</details>

#### Why can anonymous inner classes NOT have constructors?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    They have no name.
</details>

#### Which category of nested classes is considered safe to serialize?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    Static member classes.
    
    Serialization converts an object's state into a byte stream. The danger with nested classes is that non-static inner classes secretly carry a reference to their enclosing (outer) instance. When you serialize the inner object, you might unintentionally serialize the entire outer object too — and when you deserialize, you may not be able to reconstruct that coupling properly.
</details>


#### Can a static member class access the private fields of its enclosing class?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    Yes.
</details>

#### What mechanism did Java 11 introduce to handle private access between nested classes at the VM level?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    Nest mate access mechanism.
</details>

#### When should a nested class be made a top-level class?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    When it serves a purpose in contexts outside of its enclosing class.
</details>

#### How can an anonymous inner class perform initialization logic since it lacks a constructor?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    By using object initialization blocks.
</details>

#### Does a static member class hold a reference to the outer class object that instantiated it?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    No.
</details>

#### What is a common use case for a static member class?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    As a public helper class or to represent a component (e.g., Map.Entry).
</details>

#### Why are nested interfaces implicitly static?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    Interfaces cannot contain instance data, making an association with an outer instance unnecessary.
</details>

#### What is an anonymous inner class in Java?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    A class that has no name and is declared and instantiated in a single expression.
</details>

#### What is the syntax for implementing an interface Runnable using an anonymous inner class?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    new Runnable() {
    public void run() { ... }
    };
    
  <img width="1690" height="782" alt="image" src="https://github.com/user-attachments/assets/7a7910a3-8e57-4e10-9659-8e0b0cc52490" />

</details>

#### Inside an anonymous inner class, what does the keyword this refer to?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    The instance of the anonymous class itself.
</details>

#### How do you access the instance of the enclosing class Outer from within an anonymous inner class?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    By using the syntax Outer.this.
  <img width="1582" height="1018" alt="image" src="https://github.com/user-attachments/assets/1e147507-fc69-4cc2-a0b5-669b279f6927" />

</details>

#### What is the compiler requirement for a local variable captured by an anonymous inner class?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    The variable must be effectively final (assigned only once).
</details>

#### What filename pattern does the Java compiler use for the first anonymous inner class defined inside Demo.java?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    Demo$1.class

   <img width="1440" height="582" alt="image" src="https://github.com/user-attachments/assets/0ad6ad11-294c-463c-a7f4-54a40a0b6fd8" />
  
</details>

#### Why can an anonymous inner class not have an explicit named constructor?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    Because it has no name.
</details>

#### In an anonymous inner class, what serves as a substitute for a constructor to perform initialization?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    An instance initializer block.
</details>

#### What is an instance initializer in Java?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    A block of code inside curly braces { } declared directly within a class body (not in a method).
</details>

#### When does an instance initializer execute relative to the class constructor?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    It executes before the constructor body.
</details>

#### What is the exact execution sequence for field initializers, instance initializers, and constructors?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    1. Field initializers
    2. Instance initializers
    3. Constructor body
  <img width="1602" height="1260" alt="image" src="https://github.com/user-attachments/assets/51d31ff3-fc1f-4700-b1ef-dd90332980f0" />
  <img width="784" height="400" alt="image" src="https://github.com/user-attachments/assets/983ca2c8-4966-4dca-b9dd-3f37a8ca6bf1" />


</details>

#### How many times does an instance initializer run?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    Every time a new instance of the class is created.
</details>

#### How do multiple instance initializers within the same class execute?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    In top-to-bottom order as they appear in the source code.
</details>

#### What is the primary difference between an instance initializer and a static initializer regarding execution frequency?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    Static runs once when the class is loaded; Instance runs per object created.
</details>

#### Can a static initializer access instance fields of a class?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    No, because static blocks run when the class is loaded, before any instance exists.
</details>

</details>

## Java Interface
<details>

<summary>
  <h2>Click to reveal.</h2>
</summary>

#### What is the core architectural purpose of a Java interface?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    To define a contract (what a class must do) without specifying implementation (how).
</details>

#### How does Java resolve the lack of multiple inheritance for classes?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    By allowing a single class to implement multiple interfaces.
</details>

#### In an interface, what are the implicit modifiers for a method signature like void start();?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    public abstract
</details>

#### Why must a class method that implements an interface method be explicitly declared public?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    Because Java prohibits reducing the visibility of a method during overriding, and interface methods are implicitly public.
</details>

#### What are the implicit modifiers for all variables declared inside an interface?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    public static final (they are constants).
</details>

#### Why is it impossible to have instance variables in a Java interface?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    Because interfaces cannot be instantiated and therefore cannot hold per-object state.
</details>

#### What was the primary historical reason for introducing default methods in Java 8?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    To allow adding new methods to interfaces (like stream() in Collection) without breaking existing implementing classes.
</details>

#### To what does a static method in a Java interface belong?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    The interface itself (it cannot be called via an instance of an implementing class).
</details>

#### What is the strict definition of a functional interface?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    An interface that contains exactly one abstract method.
</details>

#### What is the relationship between functional interfaces and lambda expressions?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    A lambda expression provides the implementation for the single abstract method of a functional interface.
</details>

#### Which functional interface has the method signature boolean test(T t)?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    Predicate<T>
</details>

#### Which functional interface has the method signature void accept(T t)?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    Consumer<T>
</details>

#### Which functional interface has the method signature R apply(T t)?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    Function<T, R>
</details>

#### What keyword is used when one interface inherits from another interface?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    extends

  <img width="1624" height="834" alt="image" src="https://github.com/user-attachments/assets/03cf1954-d1eb-41b6-b8e0-4e484de9cdaa" />

</details>

#### What is the result of attempting to execute 'new List<String>();'?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    A compilation error (interfaces cannot be instantiated).
    
  <img width="1572" height="378" alt="image" src="https://github.com/user-attachments/assets/8bda6b67-dbd3-45b2-be14-ab9b97b0eaea" />

</details>

#### What is the fundamental difference between extends and implements in Java?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    extends creates an is-a relationship (inherits implementation), while implements creates a can-do relationship (fulfills a contract).

</details>

</details>

## Java List
<details>

<summary>
  <h2>Click to reveal.</h2>
</summary>

#### What is the fundamental definition of a List in Java?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    An ordered collection of elements.

</details>

#### Before Generics were introduced, what data type did a List internally use to store all elements?
<details>
  <summary>
    Click to reveal answer.
  </summary>

   Object.

</details>

#### Why was it legally possible to add both a String and an Integer to the same List in pre-generics Java?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    Because the list treated every element as an Object, the root parent class.

</details>

#### In pre-generics Java, what is required when retrieving an element from a List to assign it to a specific type like String?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    A manual cast (e.g., (String) names.get(0)).

</details>

#### Why does the compiler throw an error if you try to assign list.get(0) directly to a String variable in pre-generics code?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    The compiler only knows the return type is Object, which is not implicitly convertible to String.

</details>

#### What specific runtime exception is thrown if a List element is manually cast to the wrong type?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    ClassCastException.

</details>


#### What was the primary architectural problem that led to the invention of Generics in Java?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    ClassCastException.

</details>

#### At what stage of the development lifecycle does a ClassCastException occur when using raw lists?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    At runtime.
  <img width="1726" height="592" alt="image" src="https://github.com/user-attachments/assets/62e90c11-9e7e-4b43-8849-62feef7affd0" />


</details>

#### In Java, if a method reassigns a parameter (e.g., param = new Object()), is the change visible to the caller?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    No, because only the local copy of the reference is reassigned.


</details>

#### In Java, if a method mutates a passed object's state (e.g., sb.append("!")), is the change visible to the caller?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    Yes, because the method and caller share the same reference to the object on the heap.


</details>

#### Why do String and Integer parameters appear to behave like primitives when "modified" inside a method?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    They are immutable; any change involves reassigning the local reference to a new object.


</details>

#### If a method performs arr[0] = 5 on an int[] parameter, is the change visible to the caller?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    Yes, because an array is an object and its elements are part of its mutable state.


</details>

#### If a method performs arr = new int[]{1, 2} on an int[] parameter, is the change visible to the caller?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    No, because this is a reassignment of the local parameter reference.


</details>

#### When an object is passed to a method, what is stored in the stack frame for that method's parameter?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    A copy of the reference (memory address) pointing to the object on the heap.


</details>

#### In the JVM memory model, where is the StringBuilder object itself stored during a method call?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    On the heap.


</details>

#### What happens to the "arrow" (reference) in the caller's stack frame when a method reassigns its own local parameter?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    Nothing; the caller's reference stays put and continues to point to the original object.


</details>

#### Why is the Java parameter passing mechanism strictly called pass-by-value, even for objects?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    Because the "value" being passed is the memory address (reference), which is copied into the method.


</details>

#### What is the implicit modifier for an interface defined inside another class?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    static
    
  <img width="1590" height="1356" alt="image" src="https://github.com/user-attachments/assets/e83cf37f-1f04-4e62-ba1c-9e24ab711bf3" />


</details>

#### What is the implicit modifier for an enum defined inside another class?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    static
    
  <img width="1612" height="1282" alt="image" src="https://github.com/user-attachments/assets/d797a44a-fbb3-4768-bff3-dd05983a25be" />



</details>

#### What is the implicit modifier for a record defined inside another class?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    static
    
  <img width="1664" height="1180" alt="image" src="https://github.com/user-attachments/assets/ab073bd3-1ccc-4d40-b7b2-2de74ffaf882" />




</details>

#### Can a nested enum access the instance fields of its enclosing outer class?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    No (because it is implicitly static).
    
  <img width="1664" height="1180" alt="image" src="https://github.com/user-attachments/assets/ab073bd3-1ccc-4d40-b7b2-2de74ffaf882" />




</details>

#### Why is a nested interface implicitly static?
<details>
  <summary>
    Click to reveal answer.
  </summary>

    It has no instance state or fields, making an association with an outer instance meaningless.
    
  <img width="1664" height="1180" alt="image" src="https://github.com/user-attachments/assets/ab073bd3-1ccc-4d40-b7b2-2de74ffaf882" />




</details>

</details>

# Java Concurrency in Practice
One of the challenges of developing concurrent programs in Java is the mismatch between the concurrency
features offered by the platform and how developers need to think about concurrency in their programs.

Threads are the easiest way to tap the computing power of multiprocessor systems. As processor counts increase exploiting
concurrency effectively will only become more important.
