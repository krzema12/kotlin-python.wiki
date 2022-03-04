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

```
if __name__ == "__main__":
    main()
```

```
def main():
    println('Hello world!')
```

```
def println(message):
    output.println_qi8yb4_k_(message)
```

The problem is that the top-level variable `output` is simply not defined.

# Comparison with JS backend

