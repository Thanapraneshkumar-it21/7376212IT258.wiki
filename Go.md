### Go Features.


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

