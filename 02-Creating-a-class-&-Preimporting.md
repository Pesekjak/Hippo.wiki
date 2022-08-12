## Pre-Importing
The first thing you need to learn in Hippo before creating your classes is a pre-importing system. If you want to import a class in skript-reflect, you use the import section. However, classes, you're going to create using Hippo don't exist yet, thus you can't import them the usual way.

To import the classes that don't exist yet and will be compiled later on, you can use the Hippo's pre-import system. It works the same way as the skript-reflect's import section.

---
**Syntax:**
* `pre[-]import` : Section for pre-importing classes.
* `<fully qualified name> [as <alias>]` : Pre-imports a class for the current script.

---
**Example:**
```js
preimport:
    org.blub.Blub
    org.blub.Bleb as MyBleb
```

---

## Creating the first class
In order to create a new class, you need to specify its modifiers, fully qualified name, and class type, class is then automatically compiled once it's parsed and loaded.

### Modifiers
Possible modifiers are `public`, `private`, `protected`, `final`, `static`, `abstract`, `transient`, `synchronized`, `volatile`, `native`, `strictfp` and `default`. All of them work the same as they would work in Java except for the default one, which is a custom one added by Hippo, adding no extra properties. (can be used for package-protected access). Keep in mind some combinations are illegal and can't be used.

### Class Types
Possible class types are `class`, `interface`, `record`, `enum` and `annotation`. They all represent their Java versions, more about how to work with them later.

---

**Syntax:**
* `%-modifiers% [skript(-| )]%classtype% <fully qualified name>[([%-pairs%])] [extends %-javatype%] [implements %-javatypes%]` : Creates new Hippo Skript Class.

---
**Example:**
```js
preimport:
    org.blub.Blub
    org.blub.Bleb

public skript class org.blub.Blub:
public skript class org.blub.Bleb:
```