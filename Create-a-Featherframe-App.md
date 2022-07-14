# Setup

First, let’s make sure that your development environment is ready.

- If you don’t have Node.js installed, [install it from here](https://nodejs.org/en/). You can figure out, if node is installed by running `node -v`
- You’ll be using your own text editor and terminal app for this tutorial.

> If you are on Windows, we recommend to switch to Linux.
> If you are not able to switch to Linux, you can install [WSL](https://docs.microsoft.com/en-us/windows/wsl/install-win10)
> to run Unix-specific commands, which we will use in this Tutorial

# Installing Featherframe
To install Featherframe, run the following command:
```
sudo npm i -g featherframe
```

# Creating the Application

To create a Featherframe App, open your terminal and use \`cd\` to go to your directory, you would like the app to be in, and run the following Command:
```
featherframe --create . "Project Title" "Project Description"
```

## Run the server

To run the server, you will to first build it:
```
featherframe --build .
```

After that, you can run the server:
```
featherframe .
```

# Welcome to Featherframe

You should see a page like this when you access [http://localhost:8080](http://localhost:8080).
This is the standard Template

![Featherframe standard Template](https://i.imgur.com/jbzHL9y.png)

> Fun fact: When you click on "/public/pages/index.js", you can see the contents of it!