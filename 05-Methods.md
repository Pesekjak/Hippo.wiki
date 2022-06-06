## Methods

Same as with fields, for each method, you have to specify its modifiers, name, and type. And at the top of this, you can specify arguments for the method. You use the Pair expression for this again. Methods can be split into 2 groups, runnable and non-runnable, right now we are going to focus on the runnable ones. To reference arguments in the method you can use the argument expression and to reference the current object in a method you can use `this` expression. Don't forget, that if you're going to make a java call on the argument, you have to put the argument expression in brackets and you can't use `this` expression inside of static methods. To return a value from a method, use the return effect, to return null use either reflect's `null` expression or don't specify the object to return.

---

**Syntax:**
* SecMethod - `%javamodifiers% %pair%\([%-pairs%]\) [throws %-javatypes%]` : Creates a new Runnable Method for the current class.
* ExprArgument - `arg[ument]-%integer%` : Argument of a Method or a Constructor.
* ExprThis - `this` : Refers to the current object in a Method or Constructor.
* EffReturn - `return %-object%` : Returns a value in a Method.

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

on load:
    set {_blub} to new Blub()
    broadcast join "Name: " and {_blub}.getName()
    Blub.setSize(20)
```