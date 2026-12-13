# Learn Go

A practical collection of Go examples covering language fundamentals, concurrency, error handling, JSON, and small real-world programs. The repository is organized as a learning notebook: open a folder, read the example, and run it independently.

## Topics Explained

### Go Essentials

#### Array

An array stores a fixed number of values of the same type, such as `[5]int`. Its length is part of the array's type, so `[3]int` and `[5]int` are different types. Arrays are useful when the maximum number of elements is known and stable.

#### Slice

A slice is a flexible view over an underlying array. It tracks a length and a capacity, so it can grow using `append`. Slices are more common than arrays in Go because they work well for lists whose size can change.

#### Maps

A map stores values by keys, such as `map[string]int`. It is useful for lookups and association, but it is not ordered. Map reads can also return a boolean that shows whether a key exists.

#### Range

`range` is a looping form for arrays, slices, maps, strings, channels, and more. It reduces index-management code and commonly returns an index and value or a key and value.

#### for-loop

Go uses `for` for every loop style: a traditional counted loop, a condition-only loop, and a `range` loop. The example demonstrates repeated execution and loop control as the foundation for iteration.

#### If-else

The `if/else` examples show decision-making based on conditions. Go can also declare a short-lived variable in the `if` initialization section, keeping that variable limited to the condition and its branches.

#### Switch

A `switch` compares a value against multiple cases. In Go, cases do not fall through automatically, which makes branching easier to read and avoids accidental execution of later cases.

#### Variable-scope

Scope defines where an identifier can be used. Variables declared inside a function or block are not normally accessible outside it. Understanding scope helps prevent name collisions and unintended state changes.

#### Pointers

A pointer stores the memory address of another value. Go uses `&` to obtain an address and `*` to read or change the value at that address. Pointers allow functions to modify original values and help share larger values without copying them.

#### Struct

A struct groups related fields into one named type, such as a person with a name and age. It is Go's main way to define application data records. Struct fields can be exported or hidden by using capital or lowercase names.

#### More-on-Struct

This example builds on basic structs with methods and more complete data modeling. Methods give a struct behavior while keeping its fields together in one meaningful unit.

#### Interface

An interface defines behavior with method signatures without specifying how that behavior is implemented. A concrete type automatically satisfies an interface if it has the required methods. This enables polymorphism: different types can be passed through the same interface parameter.

#### More-on-Interface

This example explores interface behavior beyond a basic definition. It helps show that interfaces describe capabilities and allow one function or API to work with multiple implementations.

#### EmptyInterface

`interface{}` and its modern alias `any` accept a value of any type. This is flexible, but the value's concrete type must be discovered or asserted when operations require type-specific behavior. Prefer a specific interface or type whenever the possible behavior is known.

#### VariadicFn

A variadic function accepts zero or more arguments of a specific type, for example `func(values ...int)`. Inside the function, the arguments are available as a slice. Variadic parameters are useful for operations such as summing values or forwarding a configurable list.

#### Defer

`defer` schedules a function call until the surrounding function returns. It is commonly used for cleanup such as closing files or unlocking resources. Deferred calls execute in last-in, first-out order.

#### Scan

This example reads user input from the terminal using Go's scanning packages. It demonstrates turning keyboard text into values that a program can store and process.

#### Enum

Go has no separate enum keyword. It commonly represents enums with named constants, usually using `const` and `iota`. This gives related constant values a clear name and type.

#### Task-1 and Task-2

These folders contain practice exercises. They are useful for applying fundamentals together, including variables, conditions, loops, collections, functions, and structs. `Task-2.md` provides a written exercise prompt; the remaining folders show executable code examples.

### Functions and Closures

#### Higher-Order Functions

The `HOF` example passes functions as arguments and returns functions as results. The `calculate` function accepts an operation, while `multiplyBy` creates a specialized function such as `double` or `triple`. This pattern separates reusable logic from variable behavior.

#### Closure

A closure is a function that captures variables from the scope where it was created. In `makeCounter`, the returned function retains access to `count`, so each call continues from the previous value. The captured value is shared by calls made through that closure and remains alive even after the outer function has returned.

A visual explanation is available in [`closure.html`](closure.html).

#### Callback-function

A callback is a function passed to another function and invoked later or during a specific operation. Callbacks allow reusable code to support custom behavior without needing to know the behavior in advance.

### Concurrency

#### concurrency

This example runs several tasks at the same time using goroutines. `sync.WaitGroup` tracks active tasks and blocks with `Wait` until their counters reach zero. It also reveals why shared variables need synchronization in concurrent programs.

#### channels

Channels provide communication between goroutines. An unbuffered channel sends a value only when another goroutine is ready to receive it. The send and receive operations therefore coordinate execution as well as transferring data.

#### buffered-channel

A buffered channel has a queue with a fixed capacity. Sends can complete until the buffer fills, even if no receiver is ready. Once full, sends block; once empty, receives block. This is useful for separating the timing of producers and consumers.

#### race-condition

A race occurs when concurrent goroutines access shared state at the same time and at least one access is a write. The counter example uses `sync.Mutex` to lock the critical section, ensuring that increments happen one at a time. A mutex is not needed for every value, but it is necessary whenever shared data could be modified concurrently without a safe channel or other synchronization mechanism.

### Data and Error Handling

#### JSON

The JSON example uses `encoding/json` to convert Go structs to JSON with `Marshal` and JSON text back into structs with `Unmarshal`. Struct tags rename fields, omit fields, or control serialization. For example, `json:"-"` prevents a field from being encoded or decoded.

#### error

Go represents ordinary failures with the `error` interface and conventions such as `value, err := operation()`. Callers should test `err != nil` before using a result when the operation may fail. This makes failure explicit and avoids hidden exception control flow.

#### CustomError

A custom error type can add fields or behavior to a basic error. It is useful when a caller needs to distinguish a particular failure or inspect an error code. Go's interfaces allow a custom type to become an `error` by implementing an `Error() string` method.

#### panic

A panic is reserved for severe, unexpected situations that indicate the program cannot safely continue along the normal path. Recovering with `recover` can stop a panic in specific deferred cleanup paths, but ordinary input, network, file, and validation failures should normally return errors instead.

#### Defer

The standalone Defer example focuses on cleanup and execution order. Defer is especially important in goroutines and file, network, or lock handling because cleanup should happen even when a function has an early return or a later statement fails.

### Mini Project: Website Health Checker

[`WebsitsHealthChecker`](WebsitsHealthChecker/main.go) performs a real-world concurrent HTTP task:

- It stores several URLs in a slice.
- Each URL is checked in its own goroutine.
- `http.Get` performs the network request.
- A result containing the URL, status, and error is sent through a channel.
- The main goroutine receives one result for each URL and reports it.
- Timing code measures how much concurrent requests reduce waiting compared with a fully sequential version.

The project combines goroutines, channels, HTTP handling, custom result structures, blocking receives, and `err != nil` checks.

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
