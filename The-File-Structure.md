# The File structure

public/         <- This is the public directory. It will be mounted to /. Put all files in here, that should be send to the browser

public/pages    <- Here belong the pages, that don't use express

public/packages <- Here should go the packages (iex. ffhooks)

middleware/     <- Here goes the Middleware

pages/          <- Every js-file in here will be handled as a express endpoint.

\*               <- Put whatever you want here

config.js       <- The Config. Without it, your featherframe application wouldn't work.