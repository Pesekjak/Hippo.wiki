## Constants
Before learning about Annotations, you first need to know what are Constants. Constants represent literals - fixed values, they can be split into 2 groups, single values, and arrays. To get a Constant you need to use the `!` prefix. They can be used as preset field values or annotation arguments

### Single constants
Let's start with the single value constants. The most primitive constants are numbers, booleans, strings, and characters. To specify a number type, you can add `B` (byte), `S` (short), `I` (int), `L` (long), `F` (float), or `D` (double) as suffixes. For example `!"Hello"` - a constant for string `"Hello"` or `!5S` - a constant for `5` (of datatype short).

#### Constants from Java Types
The second 2 types of single constants are a class reference and enum value, to get these you connect the Java Type for the class and the name of the enum using `:`, for class reference, you use `class` as the path. For example `!Blub:class` for class reference of class `Blub` or `!EventPriority:NORMAL` as `NORMAL` enum reference of class [EventPriority](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/EventPriority.html).

### Array Constants
Array constants are very similar, you just group more constants in square brackets and prefix the whole thing again with `!`, for example `![!"Hello", !"World"]`

---

**Syntax:**
* ExprConstant - `\!(%-number%[(1¦B|2¦S|3¦I|4¦L|5¦F|6¦D)]|%-boolean%|%-string%|%-character%|%-javatype%\:<([a-zA-Z_$][a-zA-Z\d_$]*\.)*[a-zA-Z_$][a-zA-Z\d_$]*>` : Represents a Literal.
* ExprConstantArray - `\!\[%-constants%\]` : Groups Constants into an special array.

---

## Annotations
In Hippo, you can use Annotations for Classes, Fields, Methods, Constructors, and Enums. When you're using arguments in annotations, you always have to specify their names, and the value of the argument has to be a Constant. To add annotations for your class, you have to use special effect. For other annotatable contents, you use syntax similar to Java, when you use it, the annotations inside of that effect are added to the stack, once the parser reaches annotatable class content, all annotations from the stack are added to it and the stack is cleared.

---

**Syntax:**
* ExprAnnotationElement - `<[a-zA-Z0-9]*> = (%-constant%|%-constantarray%)` : Refers to element of an Annotation.
* ExprAnnotation - `\@%-javatype%[\([%-annotationelements%]\)]` : Creates a new Annotation.
* EffStackingAnnotation - `%annotations%` : Annotates the next Field, Method or Constructor.
* EffAnnotations - `annotations: %annotations%` : Sets Annotations for a current class.

---

**Example:**
```js
import:
    java.lang.String
    java.lang.Deprecated

preimport:
    org.blub.Blub

public skript class org.blub.Blub:
    private String name
    
    public Blub(String name) super():
        postinit:
            set this.name to arg-1 ? "Blub"
    
    @Deprecated
    public String getName():
        return this.name

on load:
    set {_blub} to new Blub("Blob")
    broadcast join "Name: " and {_blub}.getName()
```