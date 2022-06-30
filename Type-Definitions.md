# Type definitions, for the ones who care

```ts
interface Config {
  name: string;
  description: string;
  customHTML?: string;
  e404page?: string;
  launch?: Array<string>;
};

interface PublicConfig {
  logEvents?: boolean
};

type VNodeArray = Array<VNode|string|VNodeArray>;

function html(...html: TaggedTemplate): VNodeArray;

function render(nodes: async ()=>Array<VNode>|()=>Array<VNode>, mnt: HTMLElement=document.body): void;
function rerender(): void;

function loadModules(modules: Array<string>): Promise<void>;
function require<T>(module: string): T|Promise<T>;

function App(props: {[name: string]: any}, children: Array<VNode>): Array<VNode>;

function getTitle(): string;
function setTitle(title: string): void;

function useState<T>(initialValue: T): [T, (value: T)=>void];
function useIDState<T>(key: string, initialValue: T): [T, (value: T)=>void];

function requireScript(path: string): void;
function requireCSS(path: string): void;

function useEffect(callback: ()=>void|(()=>void), deps?: any|Array<any>): void;

function useRef<T>(initialValue: T): {current: T};

function useReducer<T>(reducer: (state: T, action: {type: string, payload: any})=>T, initialValue: T): [T, ({type: string, payload: any})=>void];

function createContext<T>(value: T, contextName: string): string;
function useContext<T>(contextName: string): T;

/**
path should contain every key in T, prefixed by ':'.
Express-alike pathmatching
*/
function matchpath<T>(path: string, pathname: string=window.location.pathname): T;

function h(tag: string, attributes?: {[name]: string, events: {[name]: string}}, ...children: VNodeArray): VNode;
```

everything should be exported from "/framework". I don't know, how to make proper typings :<