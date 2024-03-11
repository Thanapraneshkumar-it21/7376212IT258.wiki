### Pushing the Go: HTTP-Server Program as Docker image
**Execute the following Commands**
1. Use the Command ```docker build -t 7376212IT258 .``` to create an image.

![image](https://github.com/Thanapraneshkumar-it21/7376212IT258/assets/95178437/cf048579-0d4d-4722-aeb5-241b1f43ed8b)

2. ```docker images``` Uses to list all the docker images.
3. The command ```docker run -p 8080:8080 -t 7376212it258``` is used to run a Docker container with specific options and configurations. 
- `docker run`: This is the command used to run a Docker container.
- `-p 8080:8080`: This option maps the host port 8080 to the container port 8080. It allows you to access the containerized application through the host's port 8080.
- `-t 7376212it258`: This option specifies the image or container tag to be used when running the container.

By running this command, you are starting a Docker container and exposing its application on port 8080 of your host machine. This allows you to access and interact with the containerized application through your web browser or other tools.
