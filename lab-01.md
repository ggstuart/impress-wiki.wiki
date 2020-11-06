# Lab 01: Tools and workflow

In this lab we will introduce the tools and explore the core workflow we will use in the module.

# Exercise 1: introduction to using the browser

This exercise is a gentle introduction to the tools and workflow required for web development.
In this module we will use [google chrome](https://www.google.com/chrome/), primarily for the development tools.

-----

## The Browser

A web browser is a tool for downloading and presenting content from the web.
Browsers implement the HTTP protocol to communicate with web servers.
Web technologies have evolved to provide a powerful user interface toolkit.

Open [this website](developer.github.com) in the [Google Chrome](https://www.google.com/chrome/) browser (NOT Internet Explorer!).

-----

## Chrome developer tools

- Use “View Page Source” and also “Inspect” (tutor to guide)

Note the difference between how the source code appears (tutor to demonstrate)

Make some notes about how you think the site works technically (tutor to give examples)

# Exercise 2: introduction to workflow

In this exercise we will introduce the programmers text editor.
We will use the [Atom](http://atom.io) editor.
If you are familiar with another editor then use it.

Create a folder for this exercise in a place of your choice, making sure you can locate it again.

Open the empty folder in Atom (be sure to use `open folder` rather than `open file`).

## Create a basic web page

Make a simple “index.html” page using your current knowledge (you can look things up if you’ve never done this before or use this empty HTML page example)
Add some visible content e.g. inside an opening and closing HTML level 1 heading tag (<h1>)
Load the page in the Chrome browser
Add content to the page
Add some content to the page and reload it in the browser each time you make a change (Windows/Mac: ctrl-R/cmd-R)
Check your code in the HTML validator and correct any errors (repeat by validating each time you add more code)
Create a “styles.css” file inside a “css” folder and link it in your HTML file by adding this line in the HTML head section: <link rel="stylesheet" href="css/styles.css">. Note how the URL in the href attribute opens the “css” folder before requesting the file!
Add the following line to your “styles.css” file: body { background: #f99; } and reload the HTML page
Try some more styles in your “styles.css” file, reloading the page each time
Add JavaScript
Create a “scripts.js” file inside a “js” folder and link to it in your HTML file just before the closing </body> tag like this: <script src="js/scripts.js"></script>
Add the following to your “scripts.js” file: alert("Hello!"); and reload the page in the browser
If the above works, change it to: console.log("Hello!");
Reload the page, open the Inspector and check the browser console panel (it should say “Hello!”)
Close down the browser, text editor and the folder containing your code
Find the folder again open it in the text editor Atom, and also open the HTML page in the browser
Conclusion
You have now completed the basic workflow for writing and running your code in a web browser.

NOTE: if you’ve finished, please set up a GitHub account if you don’t have one.

You should also revisit the lecture slides and try the CSS styling.
