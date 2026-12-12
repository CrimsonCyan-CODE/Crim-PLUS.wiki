# 📖 Crim+ Syntax Reference

This page covers the core syntax used in Crim+ programs.

## 🗣️ Output

Use `say` to display text or values.

```crim
say "Hello, World!"
say 123
say "The answer is " and 42
```

## 📦 Variables

Use `set` to create or update variables.

```crim
set name to "Crimson"
set score to 100

say name
say score
```

## 🔀 Conditions

Use `if` and `anything else` to control program flow.

```crim
if score is 100, then do:
    say "Perfect!"
anything else:
    say "Try again!"
```

## 🔁 Loops

Use `forever` to repeat a block of code.

```crim
forever:
    say "Hello!"
    stop
```

Use `stop` to exit the current loop.

## 🧩 Instructions

Instructions let you define reusable blocks of code.

```crim
instruction to greet:
    say "Hello!"
end instruction

perform greet
```

## 🔧 Modules

Use `this script uses:` to load a module.

```crim
this script uses: mathtools
```

## 💾 Persistent Values

Crim+ supports persistent values that can be stored and retrieved between program runs.

```crim
remember "player_name" as "Crimson"
recall "player_name"
forget "player_name"
```

## 📣 Messages

Messages allow parts of a program to communicate using broadcasts.

See the relevant built-in features documentation for details.

## 🛡️ Error Handling

Crim+ includes error-handling functionality to help programs respond to problems.

See [[Built-in Features]] for more information.

## 🐍 Python Explanations

Crim+ includes a command-line explanation feature that can show Python equivalents for supported Crim+ code.

```bash
crim --explain "path/to/program.crim"
```

Some features may only have Crim+ representations, and certain Python equivalents may be approximations.

---

**Next:** [[Built-in Features]]