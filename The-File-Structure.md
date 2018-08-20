Every file in Gum is a class of the same name. For example `Main.gum` defines a class called `Main`. Within this file, there are a set of global expressions:
```
// This is a comment
/* This is a
 * Multiline comment
 */

// This imports another class to use
import some.other.Class

// This defines a variable
x = 5

// This defines a function (a variable pointing to a lambda):
y = <> {
    // Do stuff here
}
```

These are called "global" expressions since some of them can only be in the global scope (for example, imports)