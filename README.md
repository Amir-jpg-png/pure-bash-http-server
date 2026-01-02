# Pure Bash Webserver

This is a webserver written in pure bash.

**Disclaimer**:

This should not under any circumstances be used in a production environment.
The purpose of this project is to learn bash and get a feel for what is possible.
Doing this project I learned that pretty much everything is possible with bash.

## Features

It is a very simple very rudimentary webserver, it only supports GET requests and it doesn't support http requests having an http body. (Yet)

It can serve the following file types:
- html/htm
- jpeg/jpg
- png
- txt
- css
- js
- json

In case you request a file that has none of the above extensions it will be seen as an octet-stream meaning if you were to open it in the browswer, the browser would try to download the file. 

This can very simply be extended with other mime types, however as mentioned before this project should just show what is possible and serve an educational purpose.

## Installation && Usage

```bash
curl -S https://raw.githubusercontent.com/Amir-jpg-png/pure-bash-http-server/refs/heads/main/bash-web-server > bwebserver

```

Then you can execute it by changing the permissions of the file to executable.
You can also get a quick documentation of the tool by running the following.

```bash
chmod +x bwebserver
./bwebserver --help
```

Unless the directory where bwebserver lives is part of your path you will have to execute it with the ./ notation so ```./bwebserver```
