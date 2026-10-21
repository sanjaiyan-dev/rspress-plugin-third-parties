# Project Technical Context & LLM Prompt

## Project File Structure & PEG Graph

```
📁 src
├── components/
│   ├── GoogleAnalytics/
│   │   ├── GlobalGoogleAnalytics.tsx
│   │   └── index.tsx
│   ├── GoogleMapsEmbed.tsx
│   ├── GoogleTagManager.tsx
│   ├── Script.tsx
│   ├── ThirdPartyScripts.tsx
│   ├── TweetEmbed.tsx
│   ├── YouTubeEmbed.tsx
│   └── utils.ts
├── index.ts
└── plugin.ts
```

### Module Dependency Graph

```mermaid
graph LR;
    index.ts --> ./components/GoogleAnalytics/index;
    index.ts --> ./components/GoogleMapsEmbed;
    index.ts --> ./components/GoogleTagManager;
    index.ts --> ./components/Script;
    index.ts --> ./components/TweetEmbed;
    index.ts --> ./components/YouTubeEmbed;
    components/YouTubeEmbed.tsx --> ./Script;
    components/YouTubeEmbed.tsx --> ./Script;
    components/YouTubeEmbed.tsx --> ./ThirdPartyScripts;
    components/GoogleAnalytics/index.tsx --> ../Script;
    components/GoogleAnalytics/GlobalGoogleAnalytics.tsx --> ./index;
    components/Script.tsx --> ./utils;
    components/GoogleMapsEmbed.tsx --> ./ThirdPartyScripts;
    components/GoogleTagManager.tsx --> ./Script;
```

---

## React Component Architecture & Explanations

### React Component Breakdown: `<YouTubeEmbed>` 

- **Props**:
  - `props` (type: `YouTubeEmbedTypes`)
- **State**: Stateless component.
- **Rendered JSX Tree**: `<ThirdPartyScriptEmbed>, <Script>` 

### React Component Breakdown: `<GoogleAnalytics>` 

- **Props**:
  - `props` (type: `GAParams`)
- **State**: Stateless component.
- **Rendered JSX Tree**: `<Script>` 

### React Component Breakdown: `<Script>` 

- **Props**:
  - `props` (type: `ScriptProps`)
- **State**: Stateless component.
- **Hooks**: Uses `useRef, useEffect` (Total Side-Effects: 2).
- **Rendered JSX Tree**: `<script>` 

### React Component Breakdown: `<GoogleMapsEmbed>` 

- **Props**:
  - `props` (type: `GoogleMapsEmbedTypes`)
- **State**: Stateless component.
- **Rendered JSX Tree**: `<ThirdPartyScriptEmbed>` 

### React Component Breakdown: `<GoogleTagManager>` 

- **Props**:
  - `props` (type: `GTMParams`)
- **State**: Stateless component.
- **Rendered JSX Tree**: `<Script>` 

### React Component Breakdown: `<TweetEmbed>` 

- **Props**:
  - `props` (type: `TweetEmbedTypes`)
- **State**: Stateless component.
- **Hooks**: Uses `useDark` (Total Side-Effects: 0).
- **Rendered JSX Tree**: `<figure>, <Tweet>, <figcaption>` 

---

## AST-Pruned Source Code Repository

> Note: Tailwind classNames and static styles have been pruned according to mode to maximize token efficiency.

### File: `index.ts`

```typescript
export * from "./components/GoogleAnalytics/index";
export * from "./components/GoogleMapsEmbed";
export * from "./components/GoogleTagManager";
export * from "./components/Script";
export * from "./components/TweetEmbed";
export * from "./components/YouTubeEmbed";

```

### File: `components/YouTubeEmbed.tsx`

```typescript
import ReactDOM from "react-dom";
import { YouTubeEmbed as TPCYouTubeEmbed } from "third-party-capital";
import type { ScriptProps } from "./Script";
import { Script } from "./Script";
import ThirdPartyScriptEmbed from "./ThirdPartyScripts";
export type YouTubeEmbedTypes = {
    height?: number;
    width?: number;
    videoid: string;
    playlabel?: string;
    params?: string;
    style?: string;
};
interface PreconnectOptions {
    crossOrigin?: "anonymous" | "use-credentials" | "";
}
const safePreconnect = (href: string, options?: PreconnectOptions)=>{
    '/* "Attempts to initiate a resource preconnect using `ReactDOM` if the necessary function is available." */';
};
export const scriptStrategy = {
    server: "beforeInteractive",
    client: "afterInteractive",
    idle: "lazyOnload",
    worker: "lazyOnload"
} as const;
const youtubePreconnectOpts = {
    crossOrigin: ""
} as const;
export function YouTubeEmbed(props: YouTubeEmbedTypes) {
    return (<ThirdPartyScriptEmbed height={props.height || null} width={props.width || null} html={html}>
			{scripts?.flatMap((script)=>{
        '/* "Maps an array of script objects into an array of React Script components, filtering out invalid or incomplete script entries." */';
    })}
		</ThirdPartyScriptEmbed>);
    "/* \"Fallback to 'lazyOnload' since Rspress/custom loader does not support web workers\" */";
}

```

### File: `components/GoogleAnalytics/index.tsx`

```typescript
"use client";
import { Script } from "../Script";
export type GAParams = {
    gaId: string;
    dataLayerName?: string;
    debugMode?: boolean;
    nonce?: string;
};
let currDataLayerName: string | undefined;
export function GoogleAnalytics(props: GAParams) {
    return (<>
			<Script id={initId} dangerouslySetInnerHTML={{
        __html: `
            window['${dataLayerName}'] = window['${dataLayerName}'] || [];
            function gtag(){window['${dataLayerName}'].push(arguments);}
            gtag('js', new Date());
            gtag('config', '${gaId}' ${debugMode ? ",{ 'debug_mode': true }" : ""});
          `
    }} nonce={nonce}/>
			<Script src={`https://www.googletagmanager.com/gtag/js?id=${gaId}`} nonce={nonce}/>
		</>);
    '/* "Configures and loads the Google Analytics tracking script using the provided client ID and debug mode status." */';
}
export function sendGAEvent(..._args: any[]) {
    '/* "eslint-disable-next-line prefer-rest-params" */';
}

```

### File: `components/GoogleAnalytics/GlobalGoogleAnalytics.tsx`

```typescript
import { GoogleAnalytics } from "./index";
export default function GlobalGoogleAnalytics() {
    const configString = process.env.RSPRESS_GA_CONFIG;
    if (!configString || configString === "null") {
        return null;
    }
    try {
        const config = typeof configString === "string" ? JSON.parse(configString) : configString;
        if (!config || !config.gaId) {
            return null;
        }
        return <GoogleAnalytics {...config}/>;
    } catch (err) {
        console.error("[rspress-plugin-third-parties] Failed to parse GA config:", err);
        return null;
    }
}

```

### File: `components/Script.tsx`

```typescript
"use client";
import type React from "react";
import type { ScriptHTMLAttributes } from "react";
import { useEffect, useRef } from "react";
import ReactDOM from "react-dom";
import { requestIdleCallback, setAttributesFromProps } from "./utils";
const ScriptCache = new Map<string, Promise<Event>>();
const LoadCache = new Set<string>();
const insertedStylesheets = new Set<string>();
export interface ScriptProps extends ScriptHTMLAttributes<HTMLScriptElement> {
    strategy?: "afterInteractive" | "lazyOnload" | "beforeInteractive";
    id?: string;
    onLoad?: (e: any) => void;
    onReady?: () => void | null;
    onError?: (e: any) => void;
    children?: React.ReactNode;
    stylesheets?: string[];
}
const safePreinit = (href: string, options: {
    as: "style" | "script";
    [key: string]: any;
}, precedence: "reset" | "low" | "medium" | "high" = "medium")=>{
    '/* "It conditionally calls a preinitialization function within ReactDOM, passing the resource link and configuration options." */';
};
const safePreload = (href: string, options: {
    as: "style" | "script";
    [key: string]: any;
})=>{
    '/* "Calls a preloading function, if available, to asynchronously load a specified resource with given options." */';
};
const insertStylesheets = (stylesheets: string[])=>{
    '/* "Inserts provided stylesheet links into the document head, utilizing React 19\'s preinit hook if available, or standard DOM manipulation otherwise." */';
};
const loadScript = (props: ScriptProps): void =>{
    const afterLoad = ()=>{
        '/* "Calls an initialization routine if ready and adds a specified key to the cache." */';
    };
    '/* "Creates and injects a script element into the document body, managing its loading state through caches and handling various configurations including source URL, inner HTML, and associated styles." */';
};
export function handleClientScriptLoad(props: ScriptProps) {
    '/* "Prevent invalid HTML attribute pollution by only passing standard props" */';
}
function loadLazyScript(props: ScriptProps) {
    '/* "Schedules the synchronous script loading function to execute during the browser\'s idle time, ensuring it runs only after the document is ready." */';
}
function addBeforeInteractiveToCache() {
    '/* "Adds cache entries for all specified scripts found on the document before the interactive phase begins." */';
}
export function initScriptLoader(scriptLoaderItems: ScriptProps[]) {
    '/* "Load third-party scripts in an optimized way inside Rspress (SSG/React)." */';
}
export function Script(props: ScriptProps): React.JSX.Element | null {
    useEffect(()=>{
        '/* "Checks if the current cache key has changed and calls a callback function if the key exists in the cache and the callback is provided." */';
    }, [
        onReady,
        cacheKey
    ]);
    useEffect(()=>{
        '/* "Checks if a resource needs loading and then loads the script asynchronously based on the defined loading strategy." */';
    }, [
        cacheKey,
        strategy,
        inlineContent
    ]);
    '/* "Load third-party scripts in an optimized way inside Rspress (SSG/React)." */';
}

```

### File: `components/utils.ts`

```typescript
export const requestIdleCallback = (typeof self !== "undefined" && self.requestIdleCallback && self.requestIdleCallback.bind(window)) || ((cb: IdleRequestCallback): number =>{
    '/* "Schedules a provided callback function to execute soon by setting a short-delayed timeout, providing a way to track elapsed time since the start of the process." */';
});
export const cancelIdleCallback = (typeof self !== "undefined" && self.cancelIdleCallback && self.cancelIdleCallback.bind(window)) || ((id: number)=>clearTimeout(id));
const DOMAttributeNames: Record<string, string> = {
    acceptCharset: "accept-charset",
    className: "class",
    htmlFor: "for",
    httpEquiv: "http-equiv",
    noModule: "noModule"
};
const ignoreProps = [
    "onLoad",
    "onReady",
    "dangerouslySetInnerHTML",
    "children",
    "onError",
    "strategy",
    "stylesheets"
];
function isBooleanScriptAttribute(attr: string): attr is "async" | "defer" | "noModule" {
    '/* "Checks if the provided attribute string is one of the recognized boolean attributes for script elements." */';
}
export function setAttributesFromProps(el: HTMLElement, props: object) {
    '/* "The function iterates through provided properties and sets corresponding HTML attributes on the element, handling special logic for boolean and script attributes." */';
}

```

### File: `components/ThirdPartyScripts.tsx`

```typescript
"use client";
export type ScriptEmbed = {
    html?: string | null;
    height?: string | number | null;
    width?: string | number | null;
    children?: React.ReactElement | React.ReactElement[];
};
export default function ThirdPartyScriptEmbed({ html, height = null, width = null, children }: ScriptEmbed) {
    return (<>
			{}
			{children}
			{}
			{html ? (<div style={{
        height: height != null ? `${height}px` : "auto",
        width: width != null ? `${width}px` : "auto"
    }} dangerouslySetInnerHTML={{
        __html: html
    }}/>) : null}
		</>);
}

```

### File: `components/GoogleMapsEmbed.tsx`

```typescript
import { GoogleMapsEmbed as TPCGoogleMapEmbed } from "third-party-capital";
import ThirdPartyScriptEmbed from "./ThirdPartyScripts";
export type GoogleMapsEmbedTypes = {
    height?: number | string;
    width?: number | string;
    mode: "place" | "view" | "directions" | "streetview" | "search";
    apiKey: string;
    style?: string;
    allowfullscreen?: boolean;
    loading?: "eager" | "lazy";
    q?: string;
    id?: string;
    center?: string;
    zoom?: string;
    maptype?: string;
    language?: string;
    region?: string;
};
export function GoogleMapsEmbed(props: GoogleMapsEmbedTypes) {
    return (<ThirdPartyScriptEmbed height={formattedProps.height || null} width={formattedProps.width || null} html={html}/>);
    '/* "Renders a third-party script embed containing the generated Google Maps HTML using provided configuration and API key." */';
}

```

### File: `components/GoogleTagManager.tsx`

```typescript
"use client";
import { Script } from "./Script";
type JSONValue = string | number | boolean | JSONValue[] | {
    [key: string]: JSONValue;
};
type GTMParamsBaseParams = {
    dataLayer?: {
        [key: string]: JSONValue;
    };
    dataLayerName?: string;
    auth?: string;
    preview?: string;
    nonce?: string;
};
type GTMParamsWithId = GTMParamsBaseParams & {
    gtmId: string;
    gtmScriptUrl?: string;
};
type GTMParamsWithScriptUrl = GTMParamsBaseParams & {
    gtmId?: string;
    gtmScriptUrl: string;
};
export type GTMParams = GTMParamsWithId | GTMParamsWithScriptUrl;
export function GoogleTagManager(props: GTMParams) {
    return (<>
			<Script id={initId} dangerouslySetInnerHTML={{
        __html: `
      (function(w,l){
        w[l]=w[l]||[];
        w[l].push({'gtm.start': new Date().getTime(),event:'gtm.js'});
        ${dataLayer ? `w[l].push(${JSON.stringify(dataLayer)})` : ""}
      })(window,'${dataLayerName}');`
    }} nonce={nonce}/>
			<Script id={scriptId} src={scriptUrl.href} nonce={nonce}/>
		</>);
    '/* "Constructs and returns the necessary React components to inject the Google Tag Manager script and initialize the data layer with specified parameters." */';
}

```

### File: `components/TweetEmbed.tsx`

```typescript
import { useDark } from "@rspress/core/runtime";
import type { ReactNode } from "react";
import { Tweet, type TweetProps } from "react-tweet";
export type TweetEmbedTypes = TweetProps & {
    theme?: "light" | "dark";
    caption?: ReactNode;
};
export const TweetEmbed = (props: TweetEmbedTypes)=>{
    return (<figure data-theme={theme}>
			<Tweet {...restProps}/>
			{caption && <figcaption>{caption}</figcaption>}
		</figure>);
    '/* "Renders an embedded Twitter tweet figure, conditionally including a caption based on the provided props." */';
};

```

### File: `plugin.ts`

```typescript
import path from "node:path";
import { fileURLToPath } from "node:url";
import type { RspressPlugin } from "@rspress/core";
export interface ThirdPartiesPluginOptions {
    googleAnalytics?: {
        gaId: string;
        dataLayerName?: string;
        debugMode?: boolean;
        nonce?: string;
    };
}
const getDirname = ()=>{
    '/* "Retrieves the directory name of the current file using either the Node.js `__dirname` global or by converting the module URL." */';
};
export function pluginThirdParties(options: ThirdPartiesPluginOptions = {}): RspressPlugin {
    '/* "This function generates a plugin configuration object that includes Google Analytics components and environment variables if the options specify them." */';
}

```


