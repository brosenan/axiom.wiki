This tutorial walks you through the steps of creating a new project and running it on a development machine.

# Prerequisites
Before you can create a new project and run it, you'll need the following installed on your machine:
- [Docker and Docker-Compose](https://docs.docker.com/compose/install/), which ship together for Mac and Windows (for Linux you'll need to install Docker and then download the Compose binary).
- Java 8
- [Leiningen](https://leiningen.org/#install) 2.7.1 and up.

# Creating a Project
The easiest way to start an Axiom project is using our Leiningen template:
```bash
$ lein new axiom-cli your-project
Generating fresh 'lein new' axiom-clj project.
```
This will create a new project name `you-project`, which will have the following structure:
```
$ cd your-project
$ find . -type d
./.gitignore
./axiom.log
./CHANGELOG.md
./doc/intro.md
./docker-compose.yml
./LICENSE
./project.clj
./README.md
./resources/public/index.html
./resources/public/tests.html
./src/your_project/core.clj
./src/your_project/core.cljs
./test/runners/browser.cljs
./test/runners/doo.cljs
./test/runners/tests.cljs
./test/your_project/core_test.clj
./test/your_project/core_test.cljs
```

This project already contains a small _todo_ application, which you can read play around with before removing it and writing your own.

# Running Required Services
Axiom needs [DynamoDB](https://aws.amazon.com/dynamodb/), [RabbitMQ](https://www.rabbitmq.com) and [Zookeeper](https://zookeeper.apache.org) to work.
Fortunately, you do not need to install them individually.

The project you created contains a `docker-compose.yml` file, which contains the specifications for three Docker containers, one for each service (DynamoDB, which is a hosted AWS service is replaced with `aws-dynamodb-local`, which server software provided by Amazon for developing software that uses DynamoDB outside the AWS environment).

To launch the services, run:
```bash
$ docker-compose up -d
```
On the first time you run this, Docker will download images for the three containers.
Depending on your network connection this may take a short while.
Once it's done, it will launch the three containers and exit.

# Launching Axiom
Now you're all set to run Axiom.
From within the root of your project, type:
```bash
$ lein axiom run
```
This will start Axiom itself.

On another shell, type:
```bash
$ lein figwheel
```
This will launch [Figwheel](https://github.com/bhauman/lein-figwheel), which will allow you to modify the client-side code and see the changes live.

Now, go to [http://localhost:3449/index.html?#?_identity=foo](http://localhost:3449/index.html?#?_identity=foo).
Port 3449 is Figwheel's default port, so you'll be asking Figwheel, not Axiom, for `index.html`.
But the ClojureScript code that will load with the page will connect to Axiom through WebSockets.
The `#?_identity=foo` part is used by the ClojureScript code on the page.
The part after the `?` is passed to Axiom as-is.
Axiom is using its development settings, in which authentication is done without _by trusting users_ (not something you should do anywhere other than development).
In this URL, we authenticate as `foo`.
Feel free to change the `_identity` to your own name.
You will need to refresh the browser for the change to take effect. 

As the page opens, you are supposed to see a button with the caption "New Task".

![New Task Button](https://raw.githubusercontent.com/brosenan/axiom/master/template/new-task-button.png)

Click that button and you should get a text box, in which you can enter a task.
Write something like `Learn Axiom`.
Create a new task and write `Create an app`.

![Two tasks](https://raw.githubusercontent.com/brosenan/axiom/master/template/two-tasks.png)

Now refresh the page.
The content you wrote is supposed to be restored after the refresh.
This is because it is persisted on the database (dynamodb-local).

To see how this part of the application has been written see the comments in [the client-side code](https://github.com/brosenan/axiom-seed/blob/master/src/my_app/core.cljs).
