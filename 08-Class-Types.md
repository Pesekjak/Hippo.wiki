## Class Types
In Hippo, you can choose from different class types to specify the functions of your class (same as in Java). You can select from `class`, `interface`, `record`, `enum` and `annotation`, you can specify it when creating a new class. You should be already familiar with `class` class type, so let's discuss the others one by one.

### Interface
Interface class is abstract and can contain methods with empty bodies. Interfaces can't have constructors so they can't extend other classes, they can't have static block and they can only have static fields. `public` is the only access modifier you can use for interfaces and also required. Methods with no bodies need to have `abstract` modifier defined.

---

**Example:**

```js
preimport:
    org.blub.IBlib

public skript interface org.blub.IBlib:
    public and abstract boolean isBlib()
    public void sendBlib():
        broadcast "Blib!"
```

---

### Record
Records are final data classes whose objective is to simply contain data and carry it between modules. You need to specify record parameters as pairs, fields for each pair, getter methods and constructor will be generated automatically, and it can have only methods, static block and static fields.

---

**Syntax:**
* `%-modifiers% [skript(-| )]record <fully qualified name>[([%-pairs%])] [implements %-javatypes%]` : Creates new Hippo Skript Record.

---
**Example:**
```js
preimport:
    org.blub.Blub

public skript record org.blub.Blub(String name, double size):
```

---

### Enum
Enum is a special class that represents a group of constants. Enum constructors have to be `private` and you need to use a special syntax to create an enum where you specify the constructor arguments.

---

**Syntax:**
* `<enum name>\[%-primitivetypes/javatypes/complextypes%]\]\([%-objects%]\)` : Creates new Enum for the current enum class.

---

**Example:**

```js
preimport:
    org.blub.enums.Blob

public skript enum org.blub.enums.Blob:
    BLOB[byte](5)
    private Blob(byte value):
        super[]()
```

---

### Annotation
Annotation is a mechanism for adding metadata information to your source code. To create an annotation class, you need to add meta-annotations to specify the scope and the target. To add a parameter to your annotation, you use abstract methods with no arguments and specify the default value using booleans, strings, characters, default values, and their arrays. Remember that data types of these methods have to correspond to their default values.

---

**Example:**

```js
import:
    java.lang.annotation.Retention
    java.lang.annotation.Target
    java.lang.annotation.RetentionPolicy
    java.lang.annotation.ElementType

preimport:
    org.blub.annotations.Bleb

@Retention(value = RetentionPolicy::RUNTIME)
@Target(value = [ElementType::Type])
public skript annotation org.blub.annotations.Bleb:
    public, abstract String key() default ""
```

---

## Extending Classes
When creating a new class, you can specify the class you want to extend, if you do so, you need to specify and call the constructor of the super class in your own constructors by specifying its arguments and provide the objects in the super call.

---

**Example:**

```js
preimport:
    org.blub.Blob
    org.blub.HippoBlob

public skript class org.blub.Blob:
    public Blob(String name, int size):
        super[]()

public skript class org.blub.HippoBlob extends Blob:
    public HippoBlob(int size):
        super[String, int]("Hippo", {_size})
```