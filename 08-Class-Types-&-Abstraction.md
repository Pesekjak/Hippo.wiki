## Class Types
In Hippo, you can choose from different class types to specify the functions of your class (Same as in Java). You can select from `class`, `interface`, `record`, `enum` and `annotation`, you can specify it when creating a new class. You should be already familiar with `class` class type, so let's discuss the others one by one.

### Interface
Interface class is abstract and can contain methods with empty bodies. Interfaces can't have constructors so they can't extend other classes and they can't have fields. To make an abstract method in the interface, use `public` and `abstract` modifiers. To make a method with the body (alternative to Java method with `default` modifier) use just the `public` modifier.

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
Records are data classes whose objective is to simply contain data and carry it between modules. You need to specify the record constructor arguments and you can't add your own constructors.

---

**Syntax:**
* EffRecord - `record: %pairs%` : Sets Record Components for a current record class.

---

**Example:**

```js
import:
    java.lang.String
    java.lang.Integer

preimport:
    org.blub.records.Blab

public skript record org.blub.records.Blab:
    record: Integer cislo, String text

    public void print():
        broadcast "%this%"
```

---

### Enum
Enum is a special class that represents a group of constants. Enum constructors have to be `private` and you need to use a special syntax to create an enum where you specify the constructor arguments only usable for enum type of classes.

---

**Syntax:**
* EffEnum - `enum <[a-zA-Z0-9]*>\\([%-objects%]\\) this\\([%-objects%]\\)` : Creates new Enum for the current enum class.

---

**Example:**

```js
import:
    java.lang.Integer

preimport:
    org.blub.enums.Blob

public skript enum org.blub.enums.Blob:
    enum BLOB(5, 500) this(byte, Integer)
    private Blob2(byte i1, Integer i2) super():
        init:
            stop trigger
```

---

### Annotation
Annotation is a mechanism for adding metadata information to your source code. To create an annotation class, you need to add meta-annotations to specify the scope and the target. To add a parameter to your annotation, you use the method effect and specify the default value using a constant.

---

**Example:**

```js
import:
    java.lang.String
    java.lang.annotation.Retention
    java.lang.annotation.Target
    java.lang.annotation.RetentionPolicy
    java.lang.annotation.ElementType

preimport:
    org.blub.annotations.Bleb

public skript annotation org.blub.annotations.Bleb:
    annotations: @Retention(value = !RetentionPolicy:RUNTIME) and @Target(value = ![!ElementType!Type])
    public String key() default ""
```

---

## Extending Classes
When creating a new class, you can specify a class you want to extend, if you do so, you need to specify and call the constructor of the superclass in your own constructors. To specify the constructor you need to specify its arguments in the constructor syntax and then you can call it inside the init section using the super call. You can run into problems when specifying the types of the arguments for example with `String`, because the expression will get parsed as item type instead of java type, to fix that you can use wrapper expression by adding `*` at the end of the java type.

---

**Syntax:**
* ExprJavaTypeWrapper - `%javatype%*` : Wrapper expression for Java Types.
* EffSuper - `super \\([%-objects%]\\)` : Calls a super Constructor defined in the current Constructor.

---

**Example:**

```js
import:
    java.lang.Integer

preimport:
    org.blub.Test1
    org.blub.Test2

public skript class org.blub.Test1:
    public Test1(int[] i, Integer i2, byte i3) super():
        init:
            stop trigger

public skript class org.blub.Test2 extends Test1:
    public Test2() super(int[], Integer, byte):
        init:
            super (new int[0], 1, 5)

```