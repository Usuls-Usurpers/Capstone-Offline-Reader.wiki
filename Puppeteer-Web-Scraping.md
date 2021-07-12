Note: The code to scrape article content will differ slightly for each website/resource.



To start, launch puppeteer which will define an instance of a browser which you can use to create a new instance of a page.
```
const puppeteer = require('puppeteer');
const browser = await puppeteer.launch();
const page = await browser.newPage();
```
Now with a page, you could do what you would with a normal browser, for example, navigate to a URL.
```
await page.goto(URL, { waitUntil: 'networkidle2' });
```
The method waitForSelector('article') waits for the div that contains all article-related information to be rendered in the DOM.
```
await page.waitForSelector('article');
```
The following function allows us access to the DOM of a given page as if we were in the console of a browser. Here we extract information using querySelector() and add it to our data object before closing out of our browser instance.
```
  const article = await page.evaluate(
    () => document.querySelector('article').innerHTML
  );
  const data = {
    article: article,
    url: URL,
    addedAt: date,
    isComplete: false,
  };
  await browser.close();
  return data;
```