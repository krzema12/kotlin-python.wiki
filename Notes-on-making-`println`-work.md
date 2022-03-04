# Code under test

```kotlin
fun main() {
    println("Hello world!")
}
```

# Current state of Python backend

Currently getting this error:

```
Traceback (most recent call last):
  File "python/e2e-tests/out/compiled.py", line 13554, in <module>
    main()
  File "python/e2e-tests/out/compiled.py", line 13551, in main
    println('Hello world!')
  File "python/e2e-tests/out/compiled.py", line 8591, in println
    output.println_qi8yb4_k_(message)
AttributeError: 'NoneType' object has no attribute 'println_qi8yb4_k_'
```

Trying to go from the top of this stack trace:

```python
if __name__ == "__main__":
    main()
```

```python
def main():
    println('Hello world!')
```

```python
def println(message):
    output.println_qi8yb4_k_(message)
```

The problem is that the top-level variable `output` is set to `None`:

```
output = None
```

# Comparison with JS backend

```js
  function main() {
    println('Hello world!');
  }
```

```js
  function println(message) {
    output.println_qi8yb4_k$(message);
  }
```

'output' is assigned a value at the bottom of the whole file, but before calling `main`:

```js
output = output$init$();
// ...
main();
```