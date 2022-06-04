## Types
Before adding new fields to your classes, you need to learn about types. Each field has its own data type, and same as in Java, you can split these Types into 2 groups, primitive and non-primitive. Hippo allows you to use both. To set a type to your field, you either use JavaType, Type, Primitive or PrimitiveType expressions.

### Primitives
You can choose from `boolean`, `char`, `byte`, `short`, `int`, `float`, `long`, `double` and `void`. All of them represent their Java variants, keep in mind using void primitive in some places is illegal.

#### Characters
To get characters in your code easily, Hippo introduces a new type for them, `character`. You can easily use it the same way you would in Java - `'X'`.

### Array Types
To make an array type, you add `[]` after the Primitive or Java Type as many times as you want, e.g. `int[]`, `Integer[]` or `Integer[][]` for multidimensional arrays.

---

**Syntax:**
* ExprType - `%javatype%<^(\[\])*>(1¦|2¦\.\.\.)`, `%javatype%\.\.\.` : Takes a Java Type and adds array and vararg information to it.
* ExprPrimitiveType - `%primitive%<^(\[\])*>(1¦|2¦\.\.\.)`, `%primitive%\.\.\.` : Takes a Primitive and adds array and vararg information to it.

---

## Fields
For each field, you have to specify its modifiers, name, and type. You use the Pair expression for that. You can predefine the value of the field by adding `= %-object%` at the end. If the value is not defined, it's either `null` or `0` when using a primitive data type. Predefining fields like that is experimental and you can encounter some issues, especially with Primitive and Array fields. Because of that setting fields in static blocks and constructors is recommended.

---

**Syntax:**
* ExprPair - `(%-primitive%|%-primitivetype%|%-javatype%|%-asmtype%) <[a-zA-Z0-9]*>` : Pairs DataType and String together.
* EffField - `%javamodifiers% %pair% [= %-object%]` : Creates a new Field for the current class.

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
    protected char blubCharacters = 'B'
    public and static Integer[] IDs

on load:
    set {_name} to new Blub().name
    broadcast "%{_name}%"
```