Note: this tutorial is aimed at programmers. It will ***not*** go through the fundamentals to understanding programming.

To create a new gum project, create a new folder and call `gum new` in that directory. It will set up the following file structure:
```
 - bin/
    - obj/
 - src/
    - Main.gum
 - .gitignore
```

From there you can then call `gum build -r` to build and run the program, producing a "Hello, World!".

# Understanding the Default Program
If you were to open up `src/main.gum` you would find:
```
static main get = <> {
    App.out.println("Hello, World!");
}
```

Lets go through this program one step at a time and understand what it means:
1. `static` means that this variable is shared by all instances of this class. You'll learn later that we are infact inside a class definition since every file in Gum is a class.
2. `main` is the name of the variable.
3. `get` means that this variable can be viewed from outside the class, but can not be written to.
4. `= <> {` sets this variable to a lambda function with no arguments. This makes the variable like a method since Gum doesn't technically support functions or methods in the standard sense and only supports lambdas.
5. `App.out.println("Hello, World!");` outputs "Hello, World!" to the console. It is calling the `println` function on the `out` static variable on the `App` class.
6. Finally, `}`, closes the lambda.

One neat feature about Gum is that anytime you see `{` and `}`, you can replace it with a single expression. So the above example can be rewritten like so:
```
static main get = <> App.out.println("Hello, World!");
```

After changing the file you can call `gum build -r` again and it should have the same output.