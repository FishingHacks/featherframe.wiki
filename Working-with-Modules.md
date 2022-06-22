Modules get installed using npm.

To use Modules, you first need to load them. You do that by calling `loadModules([names-of-modules])`

After that, we can use the `require` function to get the exports.

Example:

```js
import { html, render, loadModules, require } from "/framework";
import { App } from "../components/App.js";

(async function() {
    await loadModules(["ffhooks", "ffrouter"]);
    const { useDocTitle } = require("ffhooks");
    const { getSiteName }

    render(()=>{
        useDocTitle("Blog - " + getSiteName());

        return html`<App />`;
    })
})();
```

Errors while loading Modules will be logged in the console.

In case a module isn't yet loaded, an error will be logged and `undefined` returned.