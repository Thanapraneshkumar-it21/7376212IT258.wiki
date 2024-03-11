[Tools Used](https://github.com/Thanapraneshkumar-it21/7376212IT258/wiki/Home)  ||  [Go programs](https://github.com/Thanapraneshkumar-it21/7376212IT258/wiki/Go-Programs)  ||  [Go: HTTP-Server](https://github.com/Thanapraneshkumar-it21/7376212IT258/wiki/Go:-HTTP-Server)  ||  [Docker](https://github.com/Thanapraneshkumar-it21/7376212IT258/wiki/Shifting-to-Docker)
### First Program in Go.

1. Open Visual Code Studio.
2. Create a folder to save Go Programs.
3. Create a file with extension of .go (hello.go).
```go
package main

import "fmt"

func main() {
    fmt.Println("Hello, World!")
}
```
4. Paste the above code in created file.
5. Save the file and run the code by using the command `go run hello.go`

### To create Artifactory(.exe file).

Run the commands
 `go build hello.go`
 `.\hello.exe `

![Screenshot 2024-03-10 101556](https://github.com/Thanapraneshkumar-it21/7376212IT258/assets/95178437/651f1899-d325-4099-bc0d-bb22f5283a02)
---
### Call code in an external package
#### Making printed message with a function from an external module.

```go
package main

import (
	"fmt"

	"rsc.io/quote"
)

func main() {
	fmt.Println("Thanapranesh Kumar ")
	fmt.Println(quote.Go())
}
```
Run the Commands in terminal
```go mod init hello```
```go mod tidy```

![Screenshot 2024-03-10 103914](https://github.com/Thanapraneshkumar-it21/7376212IT258/assets/95178437/36ac2224-59ef-4630-ad85-a117b77cf0fd)
![Screenshot 2024-03-10 103926](https://github.com/Thanapraneshkumar-it21/7376212IT258/assets/95178437/dc938747-6142-4c20-940e-c37d332f3711)
---

### Creating a Go module

1. Open a command prompt and cd to home directory.
2. Create a greetings directory for Go module source code.
3. Starting module using the command ```go mod init example.com/greetings```.<br>
Run the go mod init command, giving the module path -- here, use example.com/greetings. If you publish a module, this must be a path from which the module can be downloaded by Go tools. That would be your code's repository.
4. Create a file in which to write your code and call it _greetings.go_. Paste the following code into your greetings.go file and save the file.
package greetings.
```go
import "fmt"

// Hello returns a greeting for the named person.
func Hello(name string) string {
    // Return a greeting that embeds the name in a message.
    message := fmt.Sprintf("Hi, %v. Welcome!", name)
    return message
}
```
---
### Calling code from another module

1. Create a hello directory for Go module source code.
2. Enable dependency tracking for the code going to write by using the command ``` go mod init example.com/hello```.
![Screenshot 2024-03-10 112333](https://github.com/Thanapraneshkumar-it21/7376212IT258/assets/95178437/df66a3f3-9143-4150-96ef-f58df948d34d)

3. In the hello directory, create a file in which to write the code and call it hello.go.
4. Write code to call the Hello function, then print the function's return value.
```go 
package main

import (
    "fmt"

    "example.com/greetings"
)

func main() {
    // Get a greeting message and print it.
    message := greetings.Hello("ThanaPranesh")
    fmt.Println(message)
}
```
5. Edit the example.com/hello module to use your local example.com/greetings<br>
   From the command prompt in the hello directory, run the following command:
   ```go mod edit -replace example.com/greetings=../greetings``` ```go mod tidy```<br>
6. At the command prompt in the hello directory, run the code to confirm that it works.```go run .```
>    Output: Hi, ThanaPranesh. Welcome!
---