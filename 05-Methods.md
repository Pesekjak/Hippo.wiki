## Methods

Same as with fields, for each method, you have to specify its modifiers, name, and data type. And at the top of this, you can specify arguments for the method. You use the pairs for this again. Methods can be split into 2 groups, runnable and non-runnable, right now we are going to focus on the runnable ones. To reference arguments in the method's code you can use the argument expression or local variable with the argument's identifier, and to reference the current object in a method you can use `this` expression. Don't forget, you can't use `this` expression inside of static methods. To return a value from a method, use the return effect, to return null use either reflect's `null` expression or don't specify the object. For varargs you add `...` at the end of the arguments line. Don't forget some modifiers and their combinations are illegal.

---

**Syntax:**
* `%modifiers% %pair%\\(%-pairs%[...]\\) [throws %-javatypes%]` : Creates a new runnable method for the current class.
* `[the] arg[ument][s](-| )<number>` : Argument of a method or a constructor.
* `this` : Refers to the current object in a method or constructor.
* `return %-object%` : Returns a value in a method.

---

**Example:**
```js
import:
    java.lang.Integer
    java.lang.String

preimport:
    org.blub.Blub

public skript class org.blub.Blub:
    private String name = "Blub"
    private and static Integer size = 10

    public String getName():
        return this.name

    public and static void setSize(Integer size):
        set Blub.size to arg-1
        broadcast "New size of %this.name%: %{_size}%"

on load:
    set {_blub} to new Blub()
    broadcast join "Name: " and {_blub}.getName()
    Blub.setSize(20)
```