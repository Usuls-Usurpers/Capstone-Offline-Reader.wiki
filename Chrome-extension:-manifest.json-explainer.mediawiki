This is what our manifest.json file looks  like:
   {
     "manifest_version": 2,
This needed to be version 2 to let us do some of the things we needed.
     "name": "Cache-22",
     "version": "1.0.3",
     "description": "Scrapes web sites and uploads the contents to the Cache-22 service.",
These 3 parts are for the user to read
     "browser_action": {
       "default_title": "Cache-22",
       "default_popup": "popup.html",
This tells the browser what to show when you click on the extension(see other wiki entry).
       "default_icon": "cache-22-180.png"
     },
     "background": {
       "page": "background.html"
This tells it where to look for a background file (see other wiki entry).
     },
     "content_security_policy": "script-src 'self' https://ajax.googleapis.com; object-src 'self'",
     "permissions": [
       "activeTab",
       "tabs"
These are the aspects of chrome we want to be allowed to read when we use the chrome API in the extensions js files.
     ]
   }