## Static Block
A static block is a section, containing a code that will run once the class is initialized, keep in mind it doesn't run once the script file is reloaded, it works the same as it would work in Java.

---
**Syntax:**
* SecStatic - `static` : Static block of a current class.

---
**Example:**
```js
preimport:
    org.blub.Blub

public skript class org.blub.Blub:
    static:
        broadcast "%Blub.class% exists!!"

on load:
    set {_blub} to new Blub()
```