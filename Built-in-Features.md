# ⚙️ Crim+ Built-in Features

Crim+ comes with several built-in features that let you create programs without needing external modules.

## 🗣️ Output

Use `say` to display information.

```crim
say "Hello, World!"
say "Score: " and 100
```

## 📦 Variables

Use `set` to create and update variables.

```crim
set username to "Player"
set score to 500
```

## 🔀 Conditions

Use `if` and `anything else` to make decisions.

```crim
if score is 500, then do:
    say "You got 500 points!"
anything else:
    say "Keep playing!"
```

## 🔁 Loops

Use `forever` to repeat instructions.

```crim
forever:
    say "Repeating..."
    stop
```

## 🧮 Mathematics

Crim+ includes built-in mathematical operations and functions.

Examples include:

- Addition, subtraction, multiplication, and division
- Exponents using `^`
- `abs`, `round`, `floor`, `ceil`, and `sqrt`
- `sum of`, `average of`, `smallest of`, and `largest of`
- Random number generation

## ⏱️ Time

Crim+ provides time-related functionality through its built-in time features.

## 💾 Persistent Values

Store information between program runs using:

```crim
remember "username" as "Player"
recall "username"
forget "username"
```

- `remember` stores a persistent value.
- `recall` retrieves a stored value.
- `forget` removes a stored value.

## 📣 Messages

Messages and broadcasts allow different parts of a program to communicate.

They can be used to organize event-driven program logic.

## 🛡️ Error Handling

Crim+ supports error handling so programs can respond to errors instead of simply stopping unexpectedly.

## 🐍 Python Explanations

Use the `--explain` command to view Python equivalents of supported Crim+ code.

```bash
crim --explain "path/to/program.crim"
```

Some translations are approximations, and certain Crim+ features are shown only in their original form.

## 🎨 Display Features

Crim+ includes a display engine for creating visual programs.

For more information, see [[Display Engine]].

## 🎵 Audio Features

Crim+ also includes an audio engine.

For more information, see [[Audio Engine]].

---

**Next:** [[Display Engine]]