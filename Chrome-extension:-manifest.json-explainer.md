  "background": { 
    "service_worker": "background.js" 
  } 

This is the heart of the chrome extension. The background services worker starts when the chrome opens with this extension on it and runs "in the background" as long as the chrome extension is installed. In ours, its only job is to keep an event listener going.

    "permissions": [
      "storage",
      "tabs",
      "activeTab",
      "scripting"
    ],

We may end up tweaking these when our extension does more, but for now I think this is all we need

    "action": {
      "default_popup": "popup.html",

"popup.html" is the file that tells chrome what to show for a popup window when you click on the chrome extension. It renders a button which is we will probably want to customize at some point in the future. it also points to "popup.js" in its script tag, which has the functionality for what to do when that button gets clicked. As of right now the click only console.logs the url of the current tag, but once we get the rest of our code working it will call whatever function sends that url to the webscraper and awaits article content to add to our database.

     "default_icon": {
        "16": "/images/get_started16.png",
        "32": "/images/get_started32.png",
        "48": "/images/get_started48.png",
        "128": "/images/get_started128.png"
      }
    },
    "icons": {
      "16": "/images/get_started16.png",
      "32": "/images/get_started32.png",
      "48": "/images/get_started48.png",
      "128": "/images/get_started128.png"
    }

These should eventually point to different icons once we have selected what we want to use. Right now they are just the ones that were made for the color change extension tutorial.
