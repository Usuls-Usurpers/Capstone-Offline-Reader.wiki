A **Progressive Web Application** is a collection of features and tools that make a website "behave" like a native app.

For this project, we need to implement three files: a service worker (serviceWorker,js), a service worker registration file (swRegister.js), and a manifest.json file.

* serviceWorker.js: This file is a programmable client-side network proxy. We will add event listeners to the different functional events in this file (i.e., install, activate, fetch). In this file we also create a cache and add the files we need to the browser's cache.

* swRegister.js: This file checks if the service worker is enabled and is compatible with our browser. 
`const swRegistration = await navigator.serviceWorker.register("serviceWorker.js", { scope: "" });` 
This process, will return a promise. If successful, we receive the ServiceWorkerRegistration object as a parameter. When we reload the page will enter the activated state immediately.
  
* manifest.json: This file specifies metadata for our application.


