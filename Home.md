Welcome to my Wiki!



# Folder Structure
/public - The Public folder. The public folder is mounted to /.

/public/pages/ - The Pages directory, for pages that'll get rendered with the render engine. This contains the scripts that get sent to the client.

/pages - Backend Pages. They should export a function, that has the parameters req and res. These are the express default Request and Response classes. They are in priority over the /public/pages.

/middleware - This folder contains middleware. Any .js file will be used as middleware. Middleware should export a function with the parameters req, res, and next. Middleware is called before the pages get sent. That's why you should call the next parameter as a function to not block traffic. req is express.Request, res is express.Response and next is express.nextFunction

# Config
The config.js file exports a function, that gets called with the path to the running app. It should export an Object.

The Object should look like this:

```js
{
    name: string,           // Application name
    description: string,    // Application description
    customHTML?: string,    // Custom HTML, see the later Headline
    e404page?: string,      // The error page that will be shown if the route is not found. It should be plain html.
    launch?: Array<string>  // An Array of paths to javascript files or executables that will be called on project start. [Not Implemented Yet]
}
```


# CustomHTML
Basically plain HTML, with some placeholders. It should look something like this:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>%title</title>
    <script src="/config.public.js"></script>
    <script src="%path" type="module"></script>
    <style>%style</style>
</head>
</html>
```
## Placeholders
`%name`          The name of the Application

`%description`   The description of the Application

`%apppath`       The absolute path to the Application. Has no use except for debugging (I guess...)

`%path`          The path to the JavaScript file. When not included as a module, the site won't have any Content on it.

`%style`         Styles used for internal sites (like the error one). Not strictly necessary, but recommended