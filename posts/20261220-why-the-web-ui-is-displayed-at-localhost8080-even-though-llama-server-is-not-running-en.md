---
title: "Why the Web UI appears at localhost:8080 even though llama-server is not running"
description: "If the Web UI is displayed in the browser even though there is no listening process on port 8080, sending an HTTP request directly with curl to isolate the issue can identify that the cause is the browser-side Service Worker cache."
pubDatetime: 2026-12-20T17:22:00+09:00
---
## Introduction

In a Windows environment, I encountered a phenomenon where accessing the following URL in a browser displayed the llama.cpp Web UI, even though I had no recollection of starting llama-server.

```
http://127.0.0.1:8080/
```

Thinking that a server might be running in the background, I investigated, and found that the cause was likely caching by the browser's Service Worker.

This article summarizes the investigation method and how to deal with it.

## 1. Check Port Usage

First, check the usage status of port 8080 in PowerShell.

```powershell
netstat -ano | findstr :8080
```

Normally, if llama-server is listening on port 8080, a process in the `LISTENING` state would be displayed.

However, this time nothing was displayed.

Just to be sure, you can also check with a PowerShell cmdlet.

```powershell
Get-NetTCPConnection -LocalPort 8080 -ErrorAction SilentlyContinue
```

The situation is that even though no listening process can be confirmed, the Web UI is displayed in the browser.

## 2. Send an HTTP Request Directly

To isolate browser-specific behavior, send an HTTP request directly using curl.

```powershell
curl.exe --noproxy "*" -v --max-time 5 http://127.0.0.1:8080/
```

With curl, HTTP communication is performed without going through the browser's Service Worker or Cache Storage.

If the connection fails here yet the Web UI is displayed in the browser, it is highly likely that the cause is browser-side caching.

## 3. The Cause Is Caching by a Service Worker

A Service Worker is a JavaScript-based mechanism that operates independently of web pages.

It is mainly used for the following purposes.

- Offline access
- Intercepting network requests
- Caching static resources
- Implementing PWA (Progressive Web Apps)
- Background synchronization

A Service Worker can return a cached response instead of the response obtained from the server in response to network requests.

This phenomenon can be explained by the following mechanism.

```
【Normal operation】

Browser
    ↓
Service Worker
    ↓
llama-server (127.0.0.1:8080)


【When the server is stopped】

Browser
    ↓
Service Worker
    ↓
Cache Storage
    ↓
Displays the cached Web UI
```

If resources such as HTML, JavaScript, and CSS are cached, the Web UI can be displayed even when llama-server is stopped.

However, inference that requires server-side processing, retrieval of the model list, and so on cannot normally be executed.

In other words, **the Web UI being displayed and the web server being running are not synonymous.**

## 4. Check the Service Worker Registration Status

In Chrome or Microsoft Edge, perform the following steps.

1. Access `http://127.0.0.1:8080/`.
2. Press the `F12` key to open the developer tools.
3. Select the `Application` tab.
4. Open `Service Workers`.
5. Check the contents of `Cache Storage`.

If a Service Worker is registered and the Web UI resources are stored in Cache Storage, this phenomenon can be explained.

It is also possible to check the registration status from the Console.

```javascript
await navigator.serviceWorker.getRegistrations()
```

The list of Cache Storage can be obtained with the following code.

```javascript
await caches.keys()
```

## 5. Delete the Service Worker and Cache

To delete them from the developer tools, perform the following operations.

1. Open `Application → Service Workers`.
2. Click `Unregister`.
3. Open `Application → Storage`.
4. Click `Clear site data`.
5. Reload the page.

Note that `Clear site data` may also delete local storage and other data besides the cache, so care is needed if you have saved settings or chat history that you need.

If you want to delete only the Service Worker and Cache Storage, run the following JavaScript in the Console.

```javascript
// Unregister the Service Worker
for (const registration of await navigator.serviceWorker.getRegistrations()) {
    await registration.unregister();
}

// Delete Cache Storage
for (const key of await caches.keys()) {
    await caches.delete(key);
}
```

After that, close and reopen the target page.

If llama-server is not running, the following error is normally displayed.

```
ERR_CONNECTION_REFUSED
```

## 6. A Hard Reload Alone May Not Solve the Problem

When you suspect browser caching, you often try a hard reload with `Ctrl + F5`.

However, a hard reload is not an operation that deletes the Service Worker registration itself or the contents of Cache Storage.

Therefore, if you want to permanently eliminate the display caused by caching, you need to unregister the Service Worker and delete Cache Storage.

## Summary

If the Web UI is displayed on localhost even though llama-server is not running, the cause may be caching by a Service Worker.

If you encounter a similar phenomenon, investigating in the following order is efficient.

1. Check the port listening status with netstat.
2. Check the HTTP connection with curl.
3. Check the Service Worker registration status.
4. Check the contents of Cache Storage.
5. Delete the Service Worker and cache as needed.

In web applications that use Service Workers, the server's running status and the display status in the browser do not necessarily match.

This is behavior worth remembering not only for local LLMs but also for troubleshooting PWAs and local development environments.
