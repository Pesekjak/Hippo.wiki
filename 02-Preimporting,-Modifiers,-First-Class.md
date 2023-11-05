## Pre-Import System

Before getting into the creation of your classes with Hippo, it's crucial to grasp the concept of the pre-import system. If you want to import a class in skript-reflect, you use the import section. However, classes, you're going to create using Hippo do not exist yet. Because of that you can not import them the usual way.

To address this issue, Hippo introduces the pre-import system, similar to skript-reflect import section but for custom classes.

---
**Syntax:**
* `pre[-]import` : Section for pre-importing classes.
* `<fully qualified name> [as <alias>]` : Pre-imports a class for the current script.

---
**Example:**
```js
preimport:
    org.blub.Blub
    hello.Foo as Bar
```

---

## Modifiers
Modifiers play a vital role in defining the visibility, behavior, and accessibility of classes and their members.
Hippo provides the same set modifiers as Java: `public`, `private`, `protected`, `final`, `static`, `abstract`, `transient`, `synchronized`, `volatile`, `native` and `strictfp`.
Plus one extra - `default`, which has no effect and can be used for package-protected access.
<details>
  <summary>More about Modifiers</summary>

  **Public**
  * Declaring a class or method as public allows it to be accessed from any other class.

  **Private**
  * Classes or methods marked as private are accessible only within the same class. They cannot be accessed from other classes.

  **Protected**
  * Protected classes or methods are accessible within the same package or by subclasses. They are not accessible from unrelated classes outside the package.

  **Final**
  * When a class or method is marked as final, it cannot be subclassed or overridden by other classes or methods.

  **Static**
  * Static classes or methods belong to the class rather than any specific instance. They can be accessed without creating an instance of the class.

  **Abstract**
  * Abstract classes cannot be instantiated and are meant to be subclassed. They may contain abstract methods, which must be implemented by the subclasses.

  **Transient**
  * Transient variables are not serialized during object serialization. They are ignored during the serialization process.

  **Synchronized**
  * Synchronized methods are used for achieving thread safety. Only one thread can execute a synchronized method at a time.

  **Volatile**
  * Volatile variables are used in multi-threaded programming to indicate that a variable's value may be changed by multiple threads simultaneously.

  **Native**
  * Native methods are implemented in a language other than Java, typically in C or C++. They provide a bridge between Java code and platform-specific code.

  **Strictfp**
  * Strictfp ensures consistent floating-point arithmetic across different platforms by adhering to IEEE 754 standards.

  **Default (Package-Protected Access)**
  * The default modifier allows classes and methods to be accessible only within the same package. It provides package-level encapsulation.
</details>

---

## Creating the first class
To create new class, you first need to pre-import it, then you can use its alias to define it. You have to choose between 3 class types: `class`, `interface` and `enum.`

* **Class** represents a blueprint for objects. It encapsulates data for the object and methods to manipulate that data.
* **Interface** defines a collection of abstract methods without any implementation. It establishes a contract that implementing classes must adhere to.
* **Enum** is a special data type that represents a fixed set of constants. Enums are often used to define a collection of related values that represent distinct categories or options.

> **Note**
> Hippo currently does not support creation of custom annotations and records.

---

**Syntax:**
* `%modifiers% (class|interface|enum) %preimport% [extends %-javatype%] [implements %-javatypes%]` : Creates new Hippo Skript Class.

---
**Example:**
```js
preimport:
    animals.Elephant
    animals.Animal

public class Elephant extends Animal:

    public Elephant():
        super[]()
```