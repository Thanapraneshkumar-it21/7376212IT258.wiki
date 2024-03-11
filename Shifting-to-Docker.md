[Tools Used](https://github.com/Thanapraneshkumar-it21/7376212IT258/wiki/Home)  ||  [Go programs](https://github.com/Thanapraneshkumar-it21/7376212IT258/wiki/Go-Programs)  ||  [Go: HTTP-Server](https://github.com/Thanapraneshkumar-it21/7376212IT258/wiki/Go:-HTTP-Server)  ||  [Docker](https://github.com/Thanapraneshkumar-it21/7376212IT258/wiki/Shifting-to-Docker)

### Pushing the Go: HTTP-Server Program as Docker image
Save the ```Dockerfile``` in http-server Directory
```dockerfile
# Create build stage based on buster image
FROM golang:latest AS builder
# Create working directory under /app
WORKDIR /app
# Copy over all go config (go.mod, go.sum etc.)
COPY go.* ./
# Install any required modules
RUN go mod download
# Copy over Go source code
COPY *.go ./
# Run the Go build and output binary under hello_go_http
RUN go build -o /hello_go_http
# Make sure to expose the port the HTTP server is using
EXPOSE 8080
# Run the app binary when we run the container
ENTRYPOINT ["/hello_go_http"]
```

**Execute the following Commands**
1. Use the Command ```docker build -t 7376212IT258 .``` to create an image.

![image](https://github.com/Thanapraneshkumar-it21/7376212IT258/assets/95178437/cf048579-0d4d-4722-aeb5-241b1f43ed8b)

2. ```docker images``` Uses to list all the docker images.
3. The command ```docker run -p 8080:8080 -t 7376212it258``` is used to run a Docker container with specific options and configurations. 
- `docker run`: This is the command used to run a Docker container.
- `-p 8080:8080`: This option maps the host port 8080 to the container port 8080. It allows you to access the containerized application through the host's port 8080.
- `-t 7376212it258`: This option specifies the image or container tag to be used when running the container.

By running this command, you are starting a Docker container and exposing its application on port 8080 of your host machine. This allows you to access and interact with the containerized application through your web browser or other tools.

![image](https://github.com/Thanapraneshkumar-it21/7376212IT258/assets/95178437/edbb9ae3-283b-4a31-988e-294416eb23e7)

**Output:**

><br>![image](https://github.com/Thanapraneshkumar-it21/7376212IT258/assets/95178437/2f2ef758-e04d-4b41-89bc-c28c9602f68c)

---

### Size of the docker image is 894 mb to reduce the size, we changing the code in ```Dockerfile```.
```Dockerfile
FROM golang:latest AS builder
WORKDIR /app
COPY go.* ./
RUN go mod download
COPY *.go ./
RUN go build -o /hello_go_http
# Create a new release build stage
FROM gcr.io/distroless/base-debian10
# Set the working directory to the root directory path
WORKDIR /
# Copy over the binary built from the previous stage
COPY --from=builder /hello_go_http /hello_go_http
EXPOSE 8080
ENTRYPOINT ["/hello_go_http"]
```
Build the image ```docker build -t 7376212it258-multistage .```<br>
Check the images size Difference ```docker images```

![image](https://github.com/Thanapraneshkumar-it21/7376212IT258/assets/95178437/72cddd58-b5d1-473a-bc72-f01ce515085f)

Now, the Size of image is 26.4 mb.

---

### Pushing the Docker image into Docker Hub

1. Login into Docker Hub account ```docker login```

![image](https://github.com/Thanapraneshkumar-it21/7376212IT258/assets/95178437/b94bca53-abf9-435f-aa05-f711a55d67f4)

2. Execute the command to create a repository in docker Hub ```docker tag 7376212it258-multistage thanapraneshkumar/golang``` 
* `docker tag` command to assign a new tag to a Docker image. 
* This command allows you to give a more meaningful or descriptive name to an image, making it easier to identify and reference later. 
* In case, you're tagging the image with the ID `7376212it258-multistage` as `thanapraneshkumar/golang`. 
* This means that you're associating the image with the `thanapraneshkumar/golang` repository, allowing you to refer to it using that name. 
* This can be useful when sharing or deploying Docker images.
3. Push the Docker image to Docker Hub ```docker push thanapraneshkumar/golang``` 
* This command allows you to upload your image to a repository, making it accessible to others or for deployment purposes. 
* It's a great way to share the containerized applications with the Docker community.

![image](https://github.com/Thanapraneshkumar-it21/7376212IT258/assets/95178437/c58b819f-a2be-42a6-af0f-68dbae23ac01)

---

