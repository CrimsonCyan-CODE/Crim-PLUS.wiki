# 👋 Getting Started with Crim+

Welcome to Crim+! This guide will walk you through creating and running your first Crim+ program.

## 📝 Your First Program

Let's start with the classic Hello World!

Create a file named `hello.crim` and add:

```crim
say "Hello, World!"
```

That's it! You've written your first Crim+ program.

## ▶️ Running Your Program

Open a terminal in the directory containing your file and run:

```bash
crim hello.crim
```

You should see:

```text
Hello, World!
```

## 📦 Variables

You can store information using `set`:

```crim
set name to "Crimson"
set age to 15

say "Hello, " and name
say "You are " and age and " years old"
```

## 🔀 Conditions

Use `if` to make decisions:

```crim
set score to 100

if score is 100, then do:
    say "Perfect score!"
anything else:
    say "Keep trying!"
```

## 🔁 Loops

Use `forever` to repeat instructions:

```crim
forever:
    say "Crim+ is awesome!"
    stop
```

`stop` ends the loop.

## 🧩 Using Modules

Crim+ supports modules that extend what your programs can do.

To use a module, add:

```crim
this script uses: mathtools
```

Then you can use the module's functionality in your program.

## 🎯 What's Next?

Now that you've written your first Crim+ program, check out the other wiki pages:

- [[Syntax Reference]] — Learn the language's syntax.
- [[Built-in Features]] — Explore built-in functionality.
- [[Rose Modules]] — Discover additional modules.
- [[CLI Reference]] — Learn about Crim+'s command-line tools.

Happy coding! 💻