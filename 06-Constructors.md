## Constructor

The last thing on our list with the basics of Hippo are constructors. Each constructor has to have modifiers and can have arguments. If no constructor is specified, the default one, public with no arguments, is used. Each constructor is split into two parts, before and after object initialization. In the part before initialization, only arguments of the constructor can be used, after initialization, you can also use `this` expression. Each constructor also has a super constructor, about them later, for now, we will keep the super arguments empty. The regex of the syntax has to match the simple name of the current class.

---

**Syntax:**
* SecConstructor - `%javamodifiers% <[a-zA-Z0-9]*>\([%-pairs%]\) super\([%-objects%]\) [throws %-javatypes%]` : Creates a new Constructor for the current class.
* SecInit - `init` : Runs in a Constructor before an object is initialized.
* SecPostInit - `postinit` : Runs in a Constructor after an object is initialized.

---

**Example:**
```js
import:
    java.lang.String

preimport:
    org.blub.Blub

public skript class org.blub.Blub:
    private String name
    
    public Blub(String name) super():
        postinit:
            set this.name to arg-1 ? "Blub"
    
    public String getName():
        return this.name

on load:
    set {_blub} to new Blub("Blob")
    broadcast join "Name: " and {_blub}.getName()
```