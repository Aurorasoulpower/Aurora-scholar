# Parameters and Return Values

## Knowledge Position

After recognizing a function as reusable behavior, learn how it receives information and gives a result back to the caller.

## Core Understanding

Parameters are input slots in a function definition. A `return` statement sends a computed value back so that the caller can store, combine, or display it later.

## Key Content

An argument is the actual value supplied in a call. `print()` shows a value to a person; `return` gives a value back to the program. These are different jobs.

## Example

```python
def square(number):
    return number * number

result = square(4)
print(result)
```

Here `number` is a parameter, `4` is an argument, and `result` receives the returned value `16`.

## Common Misconceptions

- Printing a result does not make it available to later code; return it when later code needs it.
- The parameter name need not match the variable name used by the caller.

## Further Resources

- [Python Tutorial: More on Defining Functions](https://docs.python.org/3/tutorial/controlflow.html#more-on-defining-functions) — official examples of parameters and return values.
