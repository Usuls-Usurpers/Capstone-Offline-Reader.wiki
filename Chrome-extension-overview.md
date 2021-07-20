In the chrome extension functions as it's own, independent environment, and as such it has its own code base. In our project it is housed in a directory called "chrome-extension" within the client directory.

This directory has 6 files in it: 2 pairs or html/js files, a png file, and a manifest.json file. You can learn more about these files in their own wiki entries, but here us a basic overview. 

manifest.json: This tells chrome (and other browsers in theory if not always in practice) how to install and run our extension.

cache-22-180.pgn: this is just an icon that the browser displays for the extension.

background html/js: this is basically like another, hidden webpage that the browsers runs "in the background," and is how extensions get around javascript being single threaded.

popup html/js: this is the miniwindow that "pops up" in the corner of the browser. In our case popup.js is where most of the extension's functionality is. It uses vanilla javascript with manual DOM manipulation and fetch requests. In theory it could use react, but we've been finding that the manifest version 3 which is needed for an extension to use react won't allow us to get the tab.url in the same files, so we went back to using an older approach.  The html file should look like a very familiar combination of html and css.

