## Constructor

The last thing on our list with the basics of Hippo are constructors. For each constructor, you need to specify modifiers and you can arguments. If no constructor is specified, the default one with no arguments is used. The first line of the constructor has to be a super call, where you specify the constructor of the superclass and the arguments, if you don't extend any class, you keep both empty and use `super[]()`. For varargs, you again add ... at the end of the arguments line. Don't forget some modifiers and their combinations are illegal and the javatype you specify as second expression of the syntax has to be the current class the constructor is in.

---

**Syntax:**
* `%modifiers% %javatype%\(%-pairs%[...]\) [throws %-javatypes%]` : Creates a new constructor for the current class.
* `super\[%-primitivetypes/javatypes/complextypes%\]\(%-objects%\)` : Creates a new constructor for the current class.

---

**Example:**
```js
import:
    java.lang.String

preimport:
    org.blub.Blub

public skript class org.blub.Blub:
    private String name
    
    public Blub(String name):
        super[]()
        set this.name to arg-1 ? "Blub"
    
    public String getName():
        return this.name

on load:
    set {_blub} to new Blub("Blob")
    broadcast join "Name: " and {_blub}.getName()
```