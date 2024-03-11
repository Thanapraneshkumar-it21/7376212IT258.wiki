# 19CB0XH - BUILDING MICROSERVICES USING GO
Install VS code and add Go Extension
![image](https://github.com/Thanapraneshkumar-it21/7376212IT258/assets/95178437/80af2a92-b120-4ac7-9d8e-a9350ca42040)
Install Go LAng
check go version
![image](https://github.com/Thanapraneshkumar-it21/7376212IT258/assets/95178437/541f6975-32a4-48aa-bea1-895e4ff5007d)
Install PostMan
Create Account in Postman
![Screenshot 2024-03-10 093754](https://github.com/Thanapraneshkumar-it21/7376212IT258/assets/95178437/2134bcc9-b475-4947-8689-2e1f0101412c)
Install Docker Desktop and Create account in Docker Hub
![image](https://github.com/Thanapraneshkumar-it21/7376212IT258/assets/95178437/b0f4cdf5-9b38-4765-a033-6d2d73b65f49)
Sign in Docker Hub
![image](https://github.com/Thanapraneshkumar-it21/7376212IT258/assets/95178437/f6fa48c6-b03b-4590-bb18-338ae5cc797d)

__________________________________________________________________________________________________________________________________________________________

Hello.go
package  main
import "fmt"
func main(){
	fmt.Println("Hello World");
}
![image](https://github.com/Thanapraneshkumar-it21/7376212IT258/assets/95178437/daa0166e-3779-4753-8d3f-7f18c1933620)

PS D:\Downloads\Golang> go run hello.go  
Hello World
![image](https://github.com/Thanapraneshkumar-it21/7376212IT258/assets/95178437/5a426793-9b02-4e85-be83-22b370dd7f69)


To create an Artifact (file.exe)
![image](https://github.com/Thanapraneshkumar-it21/7376212IT258/assets/95178437/c7aaf665-42fd-4d17-9f11-2a5eb90aa4ca)
o/p : hello world

if the hello.go is edited we have to build again to See the o/p of new code
package  main
import "fmt"
func main(){
	fmt.Println("Thanapranesh Kumar ");
}
![image](https://github.com/Thanapraneshkumar-it21/7376212IT258/assets/95178437/0028056f-33e8-4e55-886e-a687b6f3d65f)
o/p:
![image](https://github.com/Thanapraneshkumar-it21/7376212IT258/assets/95178437/258aba23-86cd-4427-a4bc-b9598abfcbc1)
PS D:\Downloads\Golang> go build hello.go
PS D:\Downloads\Golang> .\hello.exe      
Thanapranesh Kumar

Call code in an external package

package main

import (
	"fmt"

	"rsc.io/quote"
)

func main() {
	fmt.Println("Thanapranesh Kumar ")
	fmt.Println(quote.Go())
}

![image](https://github.com/Thanapraneshkumar-it21/7376212IT258/assets/95178437/86b5a198-1a36-4863-8206-d1e5d9bf8180)

 PS D:\Downloads\Golang> go run hello.go
Thanapranesh Kumar 
Don't communicate by sharing memory, share memory by communicating.
PS D:\Downloads\Golang> go mod init hello
go: D:\Downloads\Golang\go.mod already exists
PS D:\Downloads\Golang> go mod tidy
go: finding module for package rsc.io/quote
go: downloading rsc.io/quote v1.5.2
go: found rsc.io/quote in rsc.io/quote v1.5.2
go: downloading rsc.io/sampler v1.3.0
go: downloading golang.org/x/text v0.0.0-20170915032832-14c0d48ead0c

![image](https://github.com/Thanapraneshkumar-it21/7376212IT258/assets/95178437/6cfb8fd0-40c5-45ab-8a5c-351e1a273ae7)

![image](https://github.com/Thanapraneshkumar-it21/7376212IT258/assets/95178437/06916db9-91c5-4627-85d4-1f38f87ec82a)



Create a Go module

PS D:\Downloads\Golang\Greetings> go mod init example.com/greetings
go: creating new go.mod: module example.com/greetings

![image](https://github.com/Thanapraneshkumar-it21/7376212IT258/assets/95178437/d94ba3c7-d0e8-4e4e-b3d4-a0fefac92689)


API
go mod init http-server
go mod tidy   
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

![image](https://github.com/Thanapraneshkumar-it21/7376212IT258/assets/95178437/b8509066-b5de-4442-b1bd-679b59b14154)

PS D:\Downloads\Golang\http-server> go run .\main.go
Server running (port=8080), route: http://localhost:8080/helloworld
post man
![image](https://github.com/Thanapraneshkumar-it21/7376212IT258/assets/95178437/a57e7acc-8b04-491e-a05a-36979a092954)


o/p browser



![image](https://github.com/Thanapraneshkumar-it21/7376212IT258/assets/95178437/4dcbf946-56aa-4af4-a3f1-41ef60de9c30)

![image](https://github.com/Thanapraneshkumar-it21/7376212IT258/assets/95178437/28745ba4-3af9-4c3a-a062-8c563feffe0e)
