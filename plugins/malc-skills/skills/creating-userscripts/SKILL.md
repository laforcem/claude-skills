---
name: creating-userscripts
description: Use when creating, fixing, testing, or publishing a userscript (Tampermonkey, ScriptCat, *.user.js), or when the user wants to hide, redirect, or change part of a website in their browser.
---

# Creating userscripts

Scripts live in the public repo `laforcem/userscripts`, one `<name>.user.js` per script at the root. Clone it or pull first. The repo is public: no account ids or personal data in code or commits.

## 1. Look at the live page first

Use ego-browser (it has the user's logins) before writing any selector. Sites differ from memory: record the real URL after redirects, and whether a nav item is a link or a button. Prefer ids, ARIA and `data-*` over class names. For a fix, reproduce the failure first and keep the old layout working.

## 2. Header

```js
// ==UserScript==
// @name         <Name>
// @namespace    https://github.com/laforcem/userscripts
// @version      1.0.0
// @description  <one line>
// @match        https://www.example.com/*
// @run-at       document-start
// @grant        none
// @license      MIT
// @downloadURL  https://raw.githubusercontent.com/laforcem/userscripts/main/<name>.user.js
// @updateURL    https://raw.githubusercontent.com/laforcem/userscripts/main/<name>.user.js
// ==/UserScript==
```

Editing a script: raise `@version`, or the manager never updates it.

At `document-start`, `document.head` may not exist. For sites that change pages without reloading, `window.navigation?.addEventListener('currententrychange', fn)` works with `@grant none`.

## 3. Test by injecting at document start

Pasting into a loaded page does not test early redirects. Write this to an `.mjs` file and run it as the ego-browser guide describes:

```js
const fs = await import("node:fs/promises");
const source = await fs.readFile("C:/abs/path/name.user.js", "utf8");
const task = await taskSpace("test userscript");
const page = task.page("p1");
await page.cdp("Page.enable");
await page.cdp("Page.addScriptToEvaluateOnNewDocument", {
  source: `if (location.hostname === "www.example.com" && window === top) (() => {\n${source}\n})();`,
  runImmediately: true,
});
await page.goto("https://www.example.com/", { timeout: 30000 });
```

Register it again in every later run. Check each behavior, plus what must NOT change (for a redirect: links that should still open). Take one screenshot.

## 4. Ship

When the user asked to push: commit straight to `main`, no branch or PR, since the update URL reads `main`. Put the `Co-Authored-By` line inside a heredoc message; the commit hook rejects it as a second `-m`.

After pushing, fetch the raw URL and confirm it serves the new `@version`.

## 5. Report

Include all of these:
- Install link: `https://raw.githubusercontent.com/laforcem/userscripts/main/<name>.user.js` (opens the manager's install screen)
- What passed
- What was not tested. Injection does not exercise the script manager.
- Anything the testing changed on the user's account (cleared badges, messages marked read)
