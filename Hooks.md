# Hooks

## What are Hooks?
Hooks hook into the render engine to give you more control.

## useState
You can import useState from featherframe. Calling it with the initialValue as argument gives you an array with the value and a function to set the Value.

Example:
```js
const {html, useState} = require("featherframe");


function render() {
const [counter, setCounter] = useState(0);

return html`<p>${counter}</p>
<button onclick=${()=>setCounter(counter + 1)}+ 1</button>`
}
```

## useIDState
You can import useIDState from featherframe. Calling it with the initialValue and key as arguments gives you an array with the value and a function to set the Value.

Example:
```js
const {html, useIDState} = require("featherframe");


export function render() {
const [counter, setCounter] = useIDState(0, "counter");

return html`<p>${counter}</p>
<button onclick=${()=>setCounter(counter + 1)}+ 1</button>`
}
```
This should give you a page with a number and a button labeled '+ 1'. On Press of the button, the Number counts up.


## useRef
useRef (also imported from featherframe) gives you an object with the children current. Changing the value doesn't rerender the page. You also can't destructure current out of it, because the Identifier isn't connected to the Object.

supplying the reference in the attribute ref to a Tag will set ref.current to the rendered HTMLObject. use useEffect to access it, as during the render phase, the old object will be in useRef.

Example:
```js
const {html, useEffect, useRef} = require("featherframe");

function render() {
const pref = useRef(null);

useEffect(()=>pref.current.textContent="custom text", pref);

return html`<p ref=${pref}>placeholder text</p>`
}
```
The page should only contain a p-element with the text content 'custom text'

## useEffect
useEffect will essentially be called after Render, when the supplied filter changed. It also can be exported from featherframe.
calling it with the function to execute and the value, if changed determines if the function get ran.

example:
```js
const {html, useEffect, useRef} = require("featherframe");

function render() {
const pref = useRef(null);

useEffect(()=>console.log("mounted!"), 0); // <- onMount
useEffect(()=>pref.current.textContent="custom text", pref); <- runs, whenever pref changes (every render, as every render there will be a new HTMLElement created)

return html`<p ref=${pref}>placeholder text</p>`
}
```
This should give you on mount (load) the console output 'mounted!'
The page should only contain a p-element with the text content 'custom text'