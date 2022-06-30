First, you need to create the outline. Do that by creating the File `App.js` in `/public`.
In that, you'll const `html`, `App` and `render` from `featherframe`:
```js
const { html, App, render } = require("featherframe");
```

next off, call the render function, and put you global site there (iex. Navbars, provider, ...). The App-Component is going to render out the Application:
```js
render(()=>html`
${""//HTM goes here}
<${App} />
`)
```

Example:
```js
const { html, App, render } = require("featherframe");
const Navbar from "./components/Navbar.js";

render(()=>
  html`
  <${Navbar} />
  <${App} />
  `
)
```

To write a Page, you need to first include some things. These are usually from `featherframe`. It will be available at all times. (except when something broke :<)

```js
const {html, render} = require("featherframe");
```

you usually start with exporting a render method. This method can be asynchronous. It should return HTM:
```js
export async function render() {
// Do Stuff

return html`
${""//HTM goes here}
`
}
```

# How to set/get the Title of the current page:
```js
const {setTile, getTile} = require("featherframe");

function appendTitle(text) {
    setTitle(getTitle() + text);
}
```

# States
The build-in function useState and useIDState can bw consted = require("featherframe").

```js
const {render, html, useState, useIDState} = require("featherframe");

export function render() {
    let [countOne, setCountOne] = useIDState("counter1", 0);
    let [countTwo, setCountTwo] = useState(0);
    return html`
        <p>${countOne.toString()}</p>
        <button onclick=${()=>setCountOne(countOne + 1)}>+1</button>
        <button onclick=${()=>setCountOne(countOne - 1)}>-1</button>
        <p>${countTwo.toString()}</p>
        <button onclick=${()=>setCountTwo(countTwo + 1)}>+1</button>
        <button onclick=${()=>setCountTwo(countTwo - 1)}>-1</button>
        `;
}
```

## Including JS and CSS files
```js
const { requireScript, requireCSS } = require("featherframe");

requireScript("path-to-script")
requireCSS("path-to-css");
```

## Effects
Effects will be called after render, when the requirements changed.
To use Effects, export `useEffect` from `featherframe`:
```js
const { useEffect } = require("featherframe");
```

`useEffect` can be called with a callback and requirements. If the requirements are not given, 0 or false, it will execute after every render. If the callback returns a function, it will be called before the next time the callback is called.

Example:
```js
const { useEffect } = require("featherframe");

export function render() {

useEffect(()=>console.log("mount"), 1);

useEffect(()=>console.log("afterRender"));

useEffect(()=>console.log("path changed"), window.location.pathname);

return []
}
```

## References
References work like states, with some changes:
- There is no set-function, you change the value
- The value is in ref.current
- Changing the value doesn't cause a rerender
- the ref-attribute, supplied with a ref-element, sets the ref-element to the rendered element

Example:
```js
const { useRef, html } = require("featherframe");

export function render() {
   const loadingRef = useRef(null);

   ${""//After 1 second, the text should change to loaded}
   useEffect(()=>setTimeout()=>loadingRef.current.textContent = "loaded", 1000);

   return html`
   <p ref=${loadingRef}>Loading...</p>
   `
}
```

## Reducer
Reducer also work useState-alike. To use Reducer, again, export `useReducer` from `featherframe`. Reducer takes as arguments a function, that takes as arguments the current state, and the action, and it should return a the new state. The second argument to useReducer is the initialValue.

naming conventions for actions:
action.type should be the capital action
action.payload is the payload
example:
```js
import notification from "./notification.js";
const { createContext, useReducer, useContext, html } = require("featherframe");

export default function NotificationProvider(props, children) {
  const [notifications, dispatch] = useReducer((state, action) => {
    if (!action.type || !action.payload) return state;
    let payload = action.payload;
    if (typeof action.type != "string") return state;
    switch (action.type) {
      case "DELETE_NOTIFICATION":
        if (payload.onClose && state.find((el) => el.id == payload.id))
          payload.onClose(payload.id);
        if (payload.id) return state.filter((el) => el.id != payload.id);
        else return state;
      case "ADD_NOTIFICATION":
        if (!payload.message || typeof payload.message != "string")
          return state;
        const id = payload.id || createID();
        if (payload.onopen) payload.onopen(id);
        if (payload.onOpen) payload.onOpen(id);
        return [
          ...state,
          {
            message: payload.message,
            title: payload.title || "",
            color: payload.color || "blue",
            timeout: payload.timeout || -1,
            onClose: payload.onClose || payload.onclose || (() => {}),
            icon: payload.icon || undefined,
            id,
            close: payload.close != false ? true : false,
            style: payload.style,
          },
        ];
      case "EDIT_NOTIFICATION":
        if (!payload.id) return state;
        return state.map((el) =>
          el.id == payload.id ? { ...el, ...payload.editedObject } : el
        );
      default:
        return state;
    }
  }, []);

  let theme = useContext("selectedColorTheme");
  theme = theme ? { ...theme.style, mode: theme.mode } : undefined;

  createContext(dispatch, "notificationProvider");

  return html`
    <style>
      .notification {
        position: relative;
        padding: 10px 5px 10px 22px;
        border-radius: 7px;
        ${theme
        ? theme.mode == "dark"
          ? ""
          : "box-shadow: 5px 5px 5px #635d5d"
        : "box-shadow: 5px 5px 5px #635d5d"};
        background-color: ${theme ? theme.background[7] : "#d4d4d4"};
        width: fit-content;
        height: fit-content;
        min-width: 440px;
        max-width: 500px;
        margin: 26px 7px 7px 16px;
        pointer-events: all;
        overflow-x: hidden;
        flex-direction: row;
        display: flex;
        right: 16px;
        bottom: 16px;
        z-index: 10000;
      }

      .notification .title {
        font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto,
          Helvetica, Arial, sans-serif, "Apple Color Emoji", "Segoe UI Emoji";
        color: ${theme ? theme.text[0] : "#000"};
      }

      .notification .content {
        font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto,
          Helvetica, Arial, sans-serif, "Apple Color Emoji", "Segoe UI Emoji";
        color: ${theme ? theme.text[1] : "#525151"};
        line-break: strict;
      }

      .notification::before {
        content: "";
        display: block;
        position: absolute;
        width: 7px;
        top: 5px;
        bottom: 5px;
        left: 4px;
        border-radius: 3px;
      }

      @keyframes popout {
        0% {
          right: 0%;
        }

        100% {
          right: -100%;
        }
      }

      .notification.close {
        animation: popout 0.4s;
        right: -110%;
      }

      .notification button.close-btn {
        width: 28px;
        height: 28px;
        display: flex;
        background-color: #0000;
        border: none;
        cursor: pointer;
        border-radius: 4px;
        justify-content: center;
        align-items: center;
        right: 10px;
        top: 10px;
        position: absolute;
        color: ${theme ? theme.text[0] : "#000"};
      }

      .notification button.close-btn:hover {
        background-color: ${theme ? theme.background[6] : "#f1f1f1"};
      }

      .notification button.close-btn:active {
        background-color: ${theme ? theme.background[6] : "#f1f1f1"};
        transform: translateY(1px);
      }

      .notification.blue::before {
        background-color: ${theme?theme.blue[5]:"#00f"};
      }

      .notification.red::before {
        background-color: ${theme?theme.red[5]:"#f00"};
      }

      .notification.yellow::before {
        background-color: ${theme?theme.yellow[5]:"#fe0"};
      }

      .notification.orange::before {
        background-color: ${theme?theme.orange[5]:"#f08c00"};
      }

      .notification.green::before {
        background-color: ${theme?theme.red[5]:"#048304"};
      }

      .notification.purple::before {
        background-color: ${theme?theme.red[5]:"#891aa5"};
      }

      .notification.icon::before {
        display: none;
      }

      .notification.icon {
        padding: 10px 5px 10px 7px;
        min-width: 453px;
      }

      .notification .body {
        margin-left: 5px;
        display: flex;
        flex-direction: column;
      }

      .notification .icon * {
        width: 40px;
        height: 40px;
        min-width: 40px;
        min-height: 40px;
        max-width: 40px;
        max-height: 40px;
      }
    </style>
    <div
      class="notification-provider"
      style="overflow-x: hidden; position: fixed; width: fit-content; height: fit-content; bottom: 0px; right: 0px; pointer-events: none;"
    >
      ${notifications
        .slice(0, 5)
        .map(
          (el) => html`
            <${notification}
              title=${el.title}
              content=${el.message}
              color=${el.color}
              timeout=${el.timeout}
              calledfromctx=${true}
              onClose=${el.onClose}
              onOpen=${el.onOpen}
              id=${el.id}
              icon=${el.icon}
              close=${el.close}
              ...${el.style ? { style: el.style } : {}}
            />
          `
        )}
    </div>
    ${children}
  `;
}

function createID() {
  const contains = Object.values(
    "abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ1234567890"
  );
  let id = "";
  for (let i = 0; i < 30; i++) {
    id += contains[Math.floor(Math.random() * contains.length)];
  }
  return id;
}
```

## Context
A Context is a way to expose an API to other components. To create one, export `createContext` from `featherframe`. To use one, export `useContext` from `featherframe`.

`createContext` takes the API (an object, function, etc) and a key. `useContext` takes that key and returns the corresponding API. `createContext` should be called in an Component, that is above everything else.

example:
```js
// /public/components/api/APIContext.js
const { createContext } = require("featherframe");
import API from "./api/index.js";

export default function exampleAPIContext() {
  createContext(API, "API");
}
```

```js
// /public/pages/projects.js
const { html, useContext } = require("featherframe");

export async function render() {
  const { fetchProjects, projectBuilder, pageBuilder } = useContext("API");
  
  const projects = new ProjectBuilder({ simple: true }).build().compile().render(await fetchProjects());

  return html`<${pageBuilder} type="flat">${projects}<//>`;
}
```

```js
// /public/App.js
const { html, render, App } = require("featherframe");
import exampleAPIContext from "./components/api/APIContext.js";
import NavigationBuilder from "./components/navigation.js";

render(()={
  const navbar = new NavigationBuilder("desktop-linux").build().compile().render;

  return html`<${exampleAPIContext}>
    <${navbar} />
    <${App} />
  <//>`
})
```