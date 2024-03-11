[Tools Used](https://github.com/Thanapraneshkumar-it21/7376212IT258/wiki/Home)  ||  [Go programs](https://github.com/Thanapraneshkumar-it21/7376212IT258/wiki/Go-Programs)  ||  [Go: HTTP-Server](https://github.com/Thanapraneshkumar-it21/7376212IT258/wiki/Go:-HTTP-Server)  ||  [Docker](https://github.com/Thanapraneshkumar-it21/7376212IT258/wiki/Shifting-to-Docker)
### Writing a basic HTTP server
1. Open a text editor and create a new directory named as http-server and create a file with ".go" extension (e.g., "main.go").
2. Import the necessary packages.
3. Define a handler function to handle incoming HTTP requests.
4. In the `main` function, set up the server and register the handler.

```go 
package main

import (
	"fmt"
	"log"
	"net/http"
)

func main() {
	http.HandleFunc("/hello", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "Hello, World!")
	})
	http.HandleFunc("/name", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "Thanapranesh Kumar")
	})
	http.HandleFunc("/regno", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "7376212IT258")
	})
	http.HandleFunc("/dept", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "IT")
	})
	http.HandleFunc("/color", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "Green")
	})

	fmt.Printf("Server running (port=8080), route: http://localhost:8080/helloworld\n")
	if err := http.ListenAndServe(":8080", nil); err != nil {
		log.Fatal(err)
	}
}

```
5. Save the file and open a terminal or command prompt.
6. Navigate to the directory where you saved the file.
7. Compile and run the Go program using the following command: ```go run .\main.go```
8. Open a web browser and visit [http://localhost:8080/](http://localhost:8080/). You should see the message "Hello, World!" displayed in the browser.

![image](https://github.com/Thanapraneshkumar-it21/7376212IT258/assets/95178437/5eab62ed-b4a5-495d-bea1-dc3a5737402e)<br>

### Checking in Postman Software

1. Open Postman on computer.
2. Create a new request by clicking on the "New" button in the top left corner.
3. In the request URL field, enter [http://localhost:8080/](http://localhost:8080/).
4. Choose the appropriate HTTP method (GET, POST, etc.) based on how the server is configured.
5. Click the "Send" button to send the request to your Go server.
6. The response from your server will be displayed in the "Body" section of the Postman interface.

![Screenshot 2024-03-10 135843](https://github.com/Thanapraneshkumar-it21/7376212IT258/assets/95178437/deb4d468-5221-4557-957c-f944aefa5643)
---




