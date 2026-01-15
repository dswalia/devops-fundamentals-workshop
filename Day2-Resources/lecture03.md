# Dockerfile

> - Docker can build images automatically by reading the instructions from a Dockerfile.
>
> - A Dockerfile is a text document that contains all the commands a user could call on the command line to assemble an image.

## Dockerfile references

- FROM
    ```
    #sets the Base Image for subsequent instructions
    FROM [--platform=<platform>] <image> [AS <name>]
    FROM [--platform=<platform>] <image>[:<tag>] [AS <name>]
    FROM [--platform=<platform>] <image>[@<digest>] [AS <name>]
    ```

- RUN
    ```
    #execute any commands in a new layer on top of the current image and commit the results
    #shell form
    RUN <command>

    #exec form
    RUN ["executable", "param1", "param2"] 
    ```

- CMD
    ```
    #to provide defaults for an executing container. There can only be one CMD instruction in a Dockerfile.
    #shell form
    CMD command param1 param2

    #exec form(prefered)
    CMD ["executable","param1","param2"]
    
    #as default parameters to ENTRYPOINT
    CMD ["param1","param2"]
    ```

- EXPOSE
    ```
    #informs Docker that the container listens on the specified network ports at runtime
    EXPOSE <port> [<port>/<protocol>...]
    ```

- ENV
    ```
    #sets the environment variable <key> to the value <value>
    ENV <key>=<value> ...
    ```

- ADD
    ```
    #copies new files, directories or remote file URLs from <src> and adds them to the filesystem of the image at the path <dest>
    ADD [--chown=<user>:<group>] [--checksum=<checksum>] <src>... <dest>
    ADD [--chown=<user>:<group>] ["<src>",... "<dest>"]
    ```

- COPY
    ```
    #copies new files or directories from <src> and adds them to the filesystem of the container at the path <dest>
    COPY [--chown=<user>:<group>] <src>... <dest>
    COPY [--chown=<user>:<group>] ["<src>",... "<dest>"]
    ```

- [ENTRYPOINT] (https://docs.docker.com/engine/reference/builder/#understand-how-cmd-and-entrypoint-interact)
    ```
    #allows you to configure a container that will run as an executable
    #exec form
    ENTRYPOINT ["executable", "param1", "param2"]

    #shell form
    ENTRYPOINT command param1 param2
    ```

- and more

## Example

### Packaging your software
- Create a folder docker-example
  ```
  mkdir docker-example
  ```

- Create hello.py in docker-example
  ```
  cd docker-example
  touch hello.py
  ```

- Add following content in hello.py
  ```
  from flask import Flask
  app = Flask(__name__)

  @app.route("/")
  def hello():
      return "Hello World!"
  ```

- Create file named Dockerfile.app.df and add following content in it.
  ```
  # syntax=docker/dockerfile:1
  FROM ubuntu:22.04

  # install app dependencies
  RUN apt-get update && apt-get install -y python3 python3-pip
  RUN pip install flask==2.1.*

  # install app
  COPY hello.py /

  # final configuration
  ENV FLASK_APP=hello
  EXPOSE 8000
  CMD flask run --host 0.0.0.0 --port 8000
  ```

- Build image and create container from your dockerfile.
  ```
  docker build -t test:latest -f Dockerfile.app.df .
  
  docker run -d -p 8000:8000 --name myapp test:latest
  ```

- Test your application
  ```
  curl http://localhost:8000
  ```

## References
- https://docs.docker.com/engine/reference/builder/

- https://docs.docker.com/build/building/packaging/
