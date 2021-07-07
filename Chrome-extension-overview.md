This is where I'll put an overview of the chrome extension:

Like the PWA, the chrome extension is built using a manifest.json file and a service worker. The Service worker is a javascript file that runs in the background while the extension is on chrome. The manifest.json file is similar to a package.json file in that it tells chrome where to find files and what to use them for.

The main function of our service worker is to listen for a click on the chrome extension and then on that event to output the URL of the current tab.

Right now the chrome extension lives in its own subdirectory of the client directory. Within this is another subdirectory holding some placeholder images for the icon/thumbnail. once we've settled on the image we are using for our icons for the PWA, we can change the manifest.json to point to that and delete this folder of placeholder images.