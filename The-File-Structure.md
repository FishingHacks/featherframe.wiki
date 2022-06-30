# The File structure

**🔴DANGER⚠️: Files and Folders that start with *, will expose the contents to the end-user in some way. DO NOT, and I repeat DO NOT put any private information there. Everyone with access to the webpage will be able to see everything in there. The '*' does not count to the folders name.**

*public/         <- This is the public directory. It will be mounted to /. Put all files in here, that should be sent to the browser. **DO NOT put private information in here.**

*public/pages    <- Here belong the pages, that don't use express. Everything will be exposed to the end-user, so **DO NOT put private information in there**

middleware/     <- Here goes the Middleware. Should call the next-function

pages/          <- Every js-file in here will be handled as an express endpoint. Do not send private information. They can contain private information as the JS-Files shouldn't reach the end-user without using an exploit

*node_modules/   <- Modules get put in here by npm. DO NOT include it in your repository, or it will get really big. **DO NOT put private information in there. Node-only packages might not work.**

*config.js                <- The Config. Without it, your feather frame application wouldn't work. About everything can be exposed to the end-user. 

*public/config.public.js   <- The public config. It is optional, and doesn't really has a use for it

*public/App.js             <- the app outline goes here

.build.json <- build file. Messing with it will likely cause the application to break. Generated using featherframe --build \<project-directory\>

***DO NOT put private information into here**