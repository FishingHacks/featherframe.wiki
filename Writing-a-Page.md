To write a Page, you need to first include some things. These are usually from /framework. It will be available at all times. (except when something broke :<)

```js
import {html, render} from "/framework"
```

you usually start with calling the render method, with the function, that returns the Application layout.

```js
render(()=>{
    // Do stuff....
    return html`
    <the>jsx for your</html> (inserted into the body)
    `
})
```

# How to set/get the Title of the current page:
```js
import {setTile, getTile} from "/framework";

function appendTitle(text) {
    setTitle(getTitle() + text);
}
```

# States
The build-in function useState and useIDState can bw imported from "/framework".

```js
import {render, html, useState, useIDState} from "/framework";

    let [countOne, setCountOne] = useIDState("counter1", 0);
    let [countTwo, setCountTwo] = useState(0);
    return html`
        <p>${countOne.toString()}</p>
        <button onclick=${()=>setCountOne(countOne + 1)}>+1</button>
        <button onclick=${()=>setCountOne(countOne - 1)}>-1</button>
        <p>${countTwo.toString()}</p>
        <button onclick=${()=>setCountTwo(countTwo + 1)}>+1</button>
        <button onclick=${()=>setCountTwo(countTwo - 1)}>-1</button>
        `
```

## Including JS and CSS files
```js
import { requireScript, requireCSS } from "/framework";

requireScript("path-to-script")
requireCSS("path-to-css");
```
why I don't use <link ...>/<script src="...">? For some reason HTM won't treat these tags like the normal tags, so you will run into an Error if you use them like that. 