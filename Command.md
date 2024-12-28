# Command Module

This page documents the **Command** module, which defines a class representing a command with a specific function and a parameter count.

---

## Overview

The **Command** class is used to define a command with a function and the expected number of parameters. This class allows for flexible command handling by associating functions with a specific signature (number of parameters).

---

## Classes

### `Command`

A class representing a command with a specific function and a parameter count.

#### Attributes:
- `command`: A callable function that will be executed by the command.
- `param_count`: An integer representing the number of parameters the command expects.

#### Methods:

##### `__init__(self, command, param_count)`
Initializes a `Command` instance with a specific function and expected parameter count.

**Args:**
- `command (callable)`: The function to be executed by the command.
- `param_count (int)`: The number of parameters the command expects.

**Usage Example:**
```python
def greet(name):
    print(f"Hello, {name}!")

greeting_command = Command(greet, 1)
```