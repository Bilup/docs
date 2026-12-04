---
title: CORS
sidebar_position: 6
---

# CORS: why your fetch block does not work

A request from a project or an extension fails, the console says something about CORS, and nothing you change in Bilup helps. That is expected. CORS is enforced by the browser, and Bilup cannot switch it off on the web.

## What CORS is

CORS (Cross-Origin Resource Sharing) decides whether a page at one origin may read a response from another origin. An origin is the scheme, host, and port: `https://com.bilup.org` and `https://example.com` are different origins even though both are HTTPS.

By default a browser lets a page *send* a cross-origin request but does not let it *read* the response. The server has to opt in by returning an `Access-Control-Allow-Origin` header that names the caller or is `*`. When the header is missing or does not match, the browser hides the response and reports a CORS error. The request may still have reached the server; only the reading is blocked.

This protects logged-in users. Without it, any page you visited could read your bank, your mail, or any other site that trusts your cookies.

## What the failure looks like

In the console you see a message such as:

```
Access to fetch at 'https://example.com/data.json' from origin
'https://com.bilup.org' has been blocked by CORS policy:
No 'Access-Control-Allow-Origin' header is present on the requested resource.
```

The project sees a rejected promise or a network error. A `fetch` wrapped in a try/catch gets the error; a block that does not handle it may simply stop.

A request with a custom header, a method other than `GET`/`POST`/`HEAD`, or a non-simple content type triggers a **preflight**: the browser first sends `OPTIONS` and waits for the server to allow the method and headers. A server can allow a simple `GET` and still fail the preflight for the real request.

## What does not help

- **Changing a Bilup setting.** There is no CORS setting in the web editor, and no addon that turns it off.
- **Disabling the compiler or using Patching.** The request is made by the page, so the same rules apply.
- **Asking the user for permission.** Bilup's security manager can ask whether a project may contact a host, but the browser's CORS check is separate and still applies.
- **Using `no-cors` mode.** It returns an opaque response you cannot read, which is rarely what a project wants.

## Fixes that work

**Use a host that sends the header.** If you only need to serve a file, put it on a static host that allows cross-origin reads.

Bilup has one built-in exception for project files: when a direct `project_url` fetch fails, it retries through `/api/proxy?url=`, a same-origin endpoint that fetches the file from the server side. That is why some non-CORS hosts still load. The endpoint is for project data, not a general-purpose proxy for blocks, and it can be unavailable or rate-limited.

**Run your own proxy.** A small server fetches the target URL and re-sends the response with `Access-Control-Allow-Origin: *`. This works because the browser talks to your server, and your server talks to the target. Public proxies exist but are unreliable and see all your traffic; do not send credentials through one.

**Use the desktop app with the restriction lifted.** The desktop app has a setting labelled **Allow extensions to access any website**. When it is on, the app rewrites CORS and CSP headers on HTTP(S) responses and lets projects and extensions read sites that would otherwise block them. Its own warning is explicit:

> This disables several web security features designed to protect you. Malicious projects or extensions will be able to access any website or device on your network.

Treat that as a real trade. Turn it on for a project you trust, not permanently. See [Installation](/getting-started/installation) for the desktop app.

**Run a packaged project?** A packaged HTML file is still a web page and still subject to the browser's CORS rules. The Packager does not remove them, so the same server-side header or proxy is needed.

## If you control the server

Return the header on the responses you want public:

```
Access-Control-Allow-Origin: *
```

For a request that needs credentials, `*` is not allowed; return the exact origin instead and add `Access-Control-Allow-Credentials: true`. For a preflighted request, answer `OPTIONS` with `Access-Control-Allow-Methods` and `Access-Control-Allow-Headers` that include what the page sends.

Keep the allowance narrow. A wildcard on a private API lets any site read it with the visitor's network position.

## Verifying the cause

Open the browser's developer tools, go to **Network**, and repeat the request. A CORS failure shows the request as blocked or failed, and the **Console** carries the reason. If the request is missing entirely, the project never sent it; if it is present with a 200 and the console still complains, the response is missing the header.

In the desktop app, the same check works with **View → Toggle Developer Tools**.

## See also

- [Embedding](/advanced/embedding)
- [Unshared Projects](/advanced/unshared-projects)
- [JavaScript and the Compiler](/advanced/javascript)
- [Installation](/getting-started/installation)
