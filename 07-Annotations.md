## Default Values
Before learning about annotations, you first need to know what default values are. You can assign different values to annotation parameters, `true`, `false`, strings, characters, default values, and their arrays. Default values represent numbers, class references, and enum references.

### Default number values
To get a number default value, you add `B`, `S`, `I`, `L`, `F`, or `D` after the number to specify its type. (byte, short, integer, long, float, or double)

### Default class and enum references
To reference class or enum, you use the `::` separator followed by the `class` keyword for class reference or enum name for the enum reference.

### Arrays of default values
To make an array out of default values, you do it the same way you would do it with anything else, surround multiple default values with square brackets.

---

**Syntax:**
* `%number%(B|S|I|L|F|D)` : Represents a number default value.
* `%primitivetype/javatype/complextype%::<path>` : Represents enum reference

---

## Annotations
You can use annotations for classes, fields, methods, constructors, and enums. When you're using arguments in annotations, you always have to specify their name, and value, which has to be boolean, string, character, default value, or their array. To add annotations, you use syntax similar to Java, when you use it, the annotations are added to the stack and once the parser reaches something that can be annotated, all annotations from the stack are added to it and the stack is cleared.

---

**Syntax:**
* `<name> = %boolean/string/character/defaultvalue/array%` : Sets the value of an annotation parameter
* `@%javatype%\(%-annotationelements%\)` : Creates a new annotation.
* `%annotations%` : Annotates the next class, field, method, constructor, or enum.

---

**Example:**
```js
import:
    java.lang.Deprecated

preimport:
    org.blub.Blub

@Deprecated
public skript class org.blub.Blub:

    private String name
    
    @Deprecated
    public String getName():
        return this.name
```