# Chapter 1
1. Installed Go on my Mac using the official installer.
2. Need to open a new terminal session to check whether Go is installed or not because the old session will not get updated.
3. Ran `go version` to confirm the installation. I got `go version go1.27.5 darwin/arm64` as the output.

## Hello world (our first Go program)
1. Every Go project is called a *module*.
2. You can create a module using the command `go mod init <name_of_the_module>`.
3. In our case, `go mod init hello_world`.
4. Running this command will create a `go.mod` file which will be present in the root of the module. The contents of the file contains:
```
module hello_world

go 1.20
```
5. The `go.mod` contains the
    * The name of the module. In this case, `hello_world`
    * The minimum supported version of Go.
    * And any other modules that our module depends on.
6. **IMPORTANT**. We shouldn't edit the contents of the `go.mod` file by hand. Instead we have to use.
    * `go get` and `go mod tidy` to manage changes to that file.

### Trying out (our first module)
1. Under the `ch1` (chapter 1) folder.
    * `cd ch1`
2. `go mod init hello_world` creates a `go.mod` in the root of the module.
3. Create our first package: `hello.go`.
4. The contents of the file:
```go
package main

import "fmt"

func main() {
fmt.Println("Hello, world!")
}
```
5. **NOTICE**: The intendation is sloppy for a reason. We will fix this using a go command shortly.

### Disecting our first program
1. The first line `package main`, is the package declaration. Within a module, Go code is organised into one or more packages. The `main` package in a Go module contains the code that starts a Go program.
2. The next line `import "fmt"` is an import declaration. Here is where you can declare all the packages that your program is going to use. In this case, we are importing the package `fmt` from the standard library.
    * **IMPORTANT**: Unlike other programming languages, Go will import the whole package. It cannot import specific types, interfaces, functions, constants or variables.
3. `func main()`. All Go programs start from the `main()` function in the `main` package.
4. The body of the function contains a single line.
    * It says that you're calling the function `Println` from the `fmt` package with the argument `"Hello, world!"`

### Building and executing the program
1. Inside the root folder, in our case its inside `ch1` folder. Run: `go build`.
    * This creates an executable called `hello_world` (or `hello_world.exe` on Windows) in the current directory.
    * Run it like `./hello_world` and you will see `"Hello, world!"` printing on the standard output.
2. **IMPORTANT:** The name of the binary matches the name in the module declaration.
    * If you want a different name for your application, or if you want to store it in a different location, use the `-o` flag.
    * For example, `go build -o hello`. This is create a binary named `hello` and you have to run it like `./hello`.

## go fmt (Formatting our Go code using the official standards)
1. The Go development tools include a command, `go fmt`, which automatically fixes the whitespace in your code to match the standard format.
    * However, it cannot fix the braces on the wrong line.
        * Try to put the `{` after `main()` in a new line and run `go build` or `go fmt ./...` and it will complain.
2. Using `./...` tells a Go tool to apply the command to all files in the current directory and all its subdirectories.
3. If we run this command on the `hello.go` program, if will be formatted like this:
```go
package main

import "fmt"

func main() {
    fmt.Println("Hello, world!")
}
```
The above is properly indented with a single tab.
4. **IMPORTANT:** Remember to run `go fmt` before you compile the code or before you even commit your source code changes to your repository! If you forget, make a separate commit that only does **go fmt ./...** so you don't hide logic changes in an avalanche of formatting changes.

### The Semicolon insertion rule
1. The `go fmt` command won't fix braces on the wrong like because of the *semicolon insertion rule*.
2. Like C or Java, Go requires semicolon at the end of every statement. But Go adds semicolon automatically by following a simple rule:
    * If the last token before a newline is any of the following, the lexer inserts a semicolon after the token:
        1. An identifier (which includes words like int and float64)
        2. A basic literal such as a number or a string constant.
        3. One of the tokens: break, continue, fallthrough, return, ++, --, ), or }
3. With this simple rule in place, we can see putting a brace in the wrong place breaks. If you write code like this:
```go
func main()
{
    fmt.Println("Hello, world!")
}
```
the semicolon insertion rule sees the `)` at the end of the `func main()` line and turns that into:
```go
func main();
{
    fmt.Println("Hello, world");
};
```
And that's not valid Go.

## go vet
1. In one class of bugs, the code is syntactically valid but quite likely incorrect.
2. The go tool includes a command called `go vet` to detect these kinds of errors.
3. Let's modify our `hello.go` code a little bit.
```go
package main

import "fmt"

func main() {
    fmt.Printf("Hello, %s!\n")
}
```
4. If we run `go build`, it compiles without an error. And when we run the compiled build, we might get something like `Hello, %!s(MISSING)!`.
5. Lets run `go vet` and see if it catches this or not.
    * `hello.go:6:21: fmt.Printf format %s reads arg #1, but call has 0 args`
6. It caught it and now we can fix it by passing in an argument for the formatting template.
7. `fmt.Printf("Hello, %s!\n", "world")
8. Now, if you build and run the code, it should print `Hello, world!`
9. **IMPORTANT:** While `go vet` catches several common programming errors, there are things it cannot detect. There are other several third-party tools out there which can help us with catching other kinds of errors, which we will see in later chapters.