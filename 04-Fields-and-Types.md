## Types
Before adding new fields to your classes, you need to learn about types. Each field has its own data type, and same as in Java, you can split these Types into 2 groups, primitive and non-primitive. Hippo allows you to use both.

### Primitives
You can choose from `boolean`, `char`, `byte`, `short`, `int`, `float`, `long`, `double` and `void`. All of them represent their Java variants, keep in mind using void primitive in some places is illegal.

#### Characters
To get characters in your code easily, Hippo introduces a new type for them, `character`. You can easily use it the same way you would in Java - `'a'`.

### Complex Types
Complex types are Java array types, to make one, you add `[]` after the Primitive or JavaType as many times as you want, e.g. `int[]`, `Integer[]`, or `Integer[][]` for multidimensional arrays.

---

**Syntax:**
* `'<character>'` : Returns a character.
* `boolean`, `char`, `byte`, `short`, `int`, `float`, `long`, `double`, `void` : Primitive data types.
* `%primitivetype|javatype%<^(\[\])*>` : Creates a ComplexType.

---

## Fields

For each field, you have to specify its modifiers, name, and data type. You use the Pair expression for that - expression that pairs data type and identifier. You can predefine the value of the field by adding `= %-object%` at the end. If the value is not defined, it's either `null` or `0` when using a primitive data type. Keep in mind, void data type is illegal and some modifiers or their combinations are as well.

---

**Syntax:**
* `(%primitivetype/javatype/complextype%) <identifier>"` : Pairs data type and identifier together.
* `%modifiers% %pair% [= %-object%]` : Creates a new field for the current class.

---
**Example:**
```js
import:
    java.lang.Integer
    java.lang.String

preimport:
    org.blub.Blub

public skript class org.blub.Blub:
    public String name = "Blub"
    protected char symbol = 'B'
    public and static Integer[] numbers

on load:
    set {_name} to new Blub().name
    broadcast "%{_name}%"
```