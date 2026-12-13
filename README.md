# Learn Go

A practical collection of Go examples covering language fundamentals, concurrency, error handling, JSON, and small real-world programs. The repository is organized as a learning notebook: open a folder, read the example, and run it independently.

## Topics

### Go Essentials

| Folder | Concepts |
|---|---|
| `Array` | Arrays and fixed-length collections |
| `Slice` | Slices, resizing, and common operations |
| `Maps` | Key-value data and map operations |
| `Range` | Iterating over arrays, slices, maps, and strings |
| `for-loop` | Loop forms and control flow |
| `If-else` | Conditional statements |
| `Switch` | Switch statements and cases |
| `Variable-scope` | Variable scope and visibility |
| `Pointers` | Addresses, dereferencing, and pointer usage |
| `Struct` | Struct types and data modeling |
| `More-on-Struct` | Struct methods and struct behavior |
| `Interface` | Interfaces and polymorphism |
| `More-on-Interface` | Additional interface patterns |
| `EmptyInterface` | `interface{}` / `any` and dynamic values |
| `VariadicFn` | Variadic function parameters |
| `Defer` | Deferred function execution |
| `Scan` | Reading console input |
| `Enum` | Constants and enum-like behavior |
| `Task-1` | Language practice task |
| `Tasks/Task-2.md` | Written Go practice task |

### Functions and Closures

| Folder | Concepts |
|---|---|
| `HOF` | Higher-order functions and function factories |
| `Closure` | Closures and captured state |
| `Callback-function` | Passing and invoking callback functions |

A visual explanation of closure memory behavior is available in [`closure.html`](closure.html).

### Concurrency

| Folder | Concepts |
|---|---|
| `concurrency` | Goroutines and `sync.WaitGroup` |
| `channels` | Unbuffered channel communication |
| `buffered-channel` | Buffered channels |
| `race-condition` | Shared state, mutexes, and race prevention |

### Data, Errors, and Control Flow

| Folder | Concepts |
|---|---|
| `JSON` | JSON marshaling and unmarshaling |
| `error` | Basic error handling |
| `CustomError` | Custom error types and behavior |
| `panic` | Panic and recovery |
| `Defer` | Guaranteed cleanup and deferred execution |

### Mini Project

[`WebsitsHealthChecker`](WebsitsHealthChecker/main.go) checks multiple websites concurrently with goroutines and channels. It demonstrates HTTP requests, channel communication, blocking receives, and basic error reporting.

## Learning Path

1. Start with `Go-Essentials/Variable-scope`, `If-else`, `for-loop`, and `Switch`.
2. Learn collections in `Array`, `Slice`, `Maps`, and `Range`.
3. Move through `Struct`, `Pointers`, and `Interface`.
4. Study functions in `HOF`, `Closure`, and `Callback-function`.
5. Explore `error`, `CustomError`, `Defer`, and `panic`.
6. Learn concurrency in `concurrency`, `channels`, `buffered-channel`, and `race-condition`.
7. Finish with `JSON` and `WebsitsHealthChecker`.

## Requirements

- Go 1.25 or later is recommended.
- The module is declared as `learngo` in [`go.mod`](go.mod).
- No external Go dependencies are currently required.

## Running an Example

Run an example from the repository root by naming its folder:

```powershell
go run ./Closure
go run ./HOF
go run ./channels
go run ./race-condition
go run ./WebsitsHealthChecker
```

You can run the root example with:

```powershell
go run .
```

Run a specific file instead:

```powershell
go run .\Go-Essentials\Interface\main.go
```

## Suggested Practice

- Modify closure counters and add separate counter instances.
- Compare buffered and unbuffered channel behavior.
- Remove the mutex from `race-condition` and run the example repeatedly.
- Add timeout handling to `WebsitsHealthChecker`.
- Add JSON round-trip examples for structs, slices, and maps.
- Turn one basic custom error into a testable function with table-driven tests.

## Repository Structure

```text
Learn-Go/
├── Go-Essentials/
├── Closure/
├── HOF/
├── Callback-function/
├── concurrency/
├── channels/
├── buffered-channel/
├── race-condition/
├── JSON/
├── error/
├── CustomError/
├── panic/
├── Defer/
├── WebsitsHealthChecker/
├── closure.html
├── go.mod
└── main.go
```

## Contributing Notes

Keep examples small and focused. Each folder should generally contain one self-contained `main.go` example. Add comments only where they clarify the Go behavior, and include expected output or a short explanation when an example is not obvious.

## License

No license has been specified for this repository. If you plan to publish or reuse this code, add a license that matches your intended use.
