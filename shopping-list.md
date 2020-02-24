# Shopping list example

## A step-by-step guide

In this example we will build a shopping-list app.

We will manage the content of an HTML unordered list ([`<ul>`][ulElement]) element using javascript code and store the results in [local storage][localStorage].


[ulElement]: https://developer.mozilla.org/en-US/docs/Web/HTML/Element/ul "The unordered list element - MDN"
[localStorage]: https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage "local storage - MDN"
-----





## 1.Build a list


Start with a blank template. Add a `<link>` to a stylesheet in the `<head>` and place a script just before the closing `</body>` tag.

In the `<body>` element, add a simple `<header>` and a single `<ul>` element.

```html
<header>
  <h1>Shopping list</h1>
</header>
<ul id="shopping"></ul>
```

This list element will become our shopping list.
Use an `<ol>` if you want numbering.
Add the attribute `id="shopping"` to the list so we can select it using [`document.getElementById`][getElementById].


[getElementById]: https://developer.mozilla.org/en-US/docs/Web/API/Document/getElementById "getElementById - MDN"

-----

Your `index.html` should look something like this.

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Shopping list</title>
  <link rel="stylesheet" href="css/styles.css">
</head>
<body>
  <header>
    <h1>Shopping list</h1>
  </header>
  <ul id="shopping"></ul>
  <script src="js/shopping.js"></script>
</body>
</html>
```


-----



## 2. Adding items

Now in the linked file `js/shopping.js` we can get a handle to the list and write a simple function to add an item to the list.

```javascript
const listElement = document.getElementById('shopping');

function addItem(item) {
  const itemElement = document.createElement('li');
  itemElement.textContent = item;
  listElement.appendChild(itemElement);
};
```

The function uses [`document.createElement`][createElement] to create an [`<li>`][li] element.
It places text in the element using [`node.textContent`][textContent] and finally inserts our new element into the DOM using [`node.appendChild`][appendChild].

[li]: https://developer.mozilla.org/en-US/docs/Web/HTML/Element/li "The list item element - MDN"
[createElement]: https://developer.mozilla.org/en-US/docs/Web/API/Document/createElement "document.CreateElement - MDN"
[textContent]: https://developer.mozilla.org/en-US/docs/Web/API/Node/textContent "node.textContent - MDN"
[appendChild]: https://developer.mozilla.org/en-US/docs/Web/API/Node/appendChild "node.appendChild - MDN"

-----






## Testing the `addItem` function

We can now add items by calling our function. Try this in the console.

```javascript
addItem('rice');
addItem('pasta');
```

We can also add multiple items from an array using [`Array.prototype.forEach`][forEach].

```javascript
function addList(list) {
  list.forEach(addItem);
}
```

Add the `addList` function to your javascript and test it in the console.

```javascript
addList(['rice', 'pasta', 'tea', 'coffee']);
```
`addItem()` is called four times, once for each value.


[forEach]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/forEach "Array.prototype.forEach - MDN"

-----






## User interface for `addItem`

We need to give the user access to these functions.

Above the list, add two elements:
- an input element with `id="newItem"` and `placeholder="new item"`
- a button with `id="addBtn"` and `"add"` as the content.

```html
<input placeholder="new item" id="newItem">
<button id="addBtn">add</button>
```

The user will type an item name into the `newItem` input and submit it to the list with the `addBtn` button.

-----


## Event listener for `addItem`

Add a simple event listener (using [`addEventListener`][addEventListener]) to our 'add' button to insert a new element into our list based on the input value.

Our first version of the event listener can be added at the bottom of the file.

```javascript
addBtn.addEventListener('click', ev => {
  addItem(newItem.value);
});
```

Type some text into the input and click the add button. This works pretty well but it has some problems.

- What happens when the input is blank?
- What happens when we click the add button more than once?

We need to add a few lines of code to smooth out this interaction.

[addEventListener]: https://developer.mozilla.org/en-US/docs/Web/API/EventTarget/addEventListener "AddEventListener - MDN"

-----

## Nicer interface (1)

First, we need to avoid adding blank items.


We do this in the `addItem` function.
When we add an item we need to check that the item isn't blank.

```JavaScript
function addItem(item) {
  if(!item) return; // <- this is new
  const itemElement = document.createElement('li');
  itemElement.textContent = item;
  listElement.appendChild(itemElement);
};
```

We have added a line that returns from the function with no action if the item is [falsy][falsy]. Read up on [logical operators][logic] if this doesn't make sense.

Try it. No more blank entries in our list.


[falsy]: https://developer.mozilla.org/en-US/docs/Glossary/Falsy "Falsy - MDN"
[logic]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Logical_Operators "Logical operators - MDN"
-----

## Nicer interface (2)

However, the same value is added multiple times if we click the button more than once.

Adapt your event listener like this.

```JavaScript
addBtn.addEventListener('click', ev => {
  addItem(newItem.value);
  newItem.value = null; //<- this
});
```

Now we clear the input by setting its value to `null` each time an item is successfully added to the list.

Try it. Now one item is added and clicking again does nothing.

-----

## 3. Clearing the list (1)

Now we can add items but they cannot be removed.
We need a function to clear the entire list.

We can do this by looping over the DOM and removing each element in turn.

```javascript
function clearList() {
  while(listElement.firstChild) {
    listElement.removeChild(listElement.firstChild);
  }
}
```
Using a [`while`][while] loop we call [`Node.firstChild`][firstChild] to identify the next element and [`Node.removeChild`][removeChild] to remove each element in turn.

Calling this function in the console now clears the list as expected.

[while]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/while "while - MDN"
[firstChild]: https://developer.mozilla.org/en-US/docs/Web/API/Node/firstChild "Node.firstChild - MDN"
[removeChild]: https://developer.mozilla.org/en-US/docs/Web/API/Node/removeChild "Node.removeChild - MDN"

-----


## Clearing the list (2)

Now we can build a simple user interface to clear the list using the `clearList()` function.

Below the list, add a button with `id="clearBtn"` and "clear" as the content.

```html
<button id="clearBtn">clear</button>
```

To clear the whole list we add an event listener to the clear button.

```Javascript
clearBtn.addEventListener('click', ev => {
  clearList();
});
```

Try it.
We now have a very basic working list.



-----

# Review


Wrap the list and these new elements in a `main` element.
The `<body>` of your `index.html` file should now look like this.

```html
<body>
  <header>
    <h1>Shopping list</h1>
  </header>
  <main>
    <input placeholder="new item" id="newItem">
    <button id="addBtn">add</button>
    <ul id="shopping"></ul>
    <button id="clearBtn">clear</button>
  </main>
  <script src="js/shopping.js"></script>
</body>
```

Spend five minutes adding some styles to make it look reasonable.

-----

## Removing individual items

The list is becoming useful but what if we make a mistake and want to remove an item from the list without starting from scratch?

We need a way to select an individual item for removal. For this, we need a button on each item. So we need to modify our `addItem` function.

```Javascript
function addItem(item) {
  const itemElement = document.createElement('li');
  itemElement.textContent = item;
  const deleteButton = document.createElement('button'); // <- new
  deleteButton.textContent = 'x';                        // <- new
  itemElement.appendChild(deleteButton);                 // <- new
  listElement.appendChild(itemElement);
};
```

We have created a new button for each element and appended it to the list item.
When we add new items, they now also contain a button which we will use to delete the individual list item.

-----

We need the new button to delete the entire `li` element. For this we use a closure.
We add an event listener to each button which removes the parent element from the list.

```Javascript
function addItem(item) {
  const itemElement = document.createElement('li');
  itemElement.textContent = item;
  const deleteButton = document.createElement('button');
  deleteButton.textContent = 'x';
  itemElement.appendChild(deleteButton);
  deleteButton.addEventListener('click', ev => { // <- new
    listElement.removeChild(itemElement);        // <- new
  });                                            // <- new
  listElement.appendChild(itemElement);
};
```

The closure means that the event listener will always have a reference to `itemElement`.
Even after the `addItem` function has completed, the scope it created, including the `const itemElement` is available to the `deleteButton` event listener.

-----

## Styles

The new buttons need to be separated from the item text.

justify the `<li>` element content using `display: flex` and `justify-content: space-between`.

```css
li {
  display: flex;
  justify-content: space-between;
}

```

This will put the text on the left and the button on the right.

Add a few more styles if you like.

-----




## Local storage

We now have a fairly functional shopping list app. The only problem is that if we close the page or reload it the list data is lost and we begin with a blank list each time.

[Local storage][localStorage] allows developers to store small amounts of data in the browser.
In the next few steps we will save the list to local storage on closing the page and load the list from local storage on opening the page.

We will use:

 - The [`DOMContentLoaded`][DOMContentLoaded] event (triggered when the page loads)
 - The [`onbeforeunload`][onbeforeunload] event (triggered before the page is closed)

[onbeforeunload]: https://developer.mozilla.org/en-US/docs/Web/API/WindowEventHandlers/onbeforeunload "beforeunload event - MDN"
[DOMContentLoaded]: https://developer.mozilla.org/en-US/docs/Web/API/Window/DOMContentLoaded_event "DOMContentLoaded event - MDN"
[localStorage]: https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage "local storage - MDN"
-----



## Save

First, we need a function to extract our item data from the DOM and store them in localStorage.

```Javascript
function save() {
  const list = [...listElement.childNodes].map(item => {
    return item.textContent.slice(0, -1);
  });
  localStorage.setItem('shopping-list', list);
}
window.addEventListener('beforeunload', save);
```

We convert the `<li>` nodes to an array using the [spread operator][spread] and use [`map`][Array.prototype.map], [textContent][textContent] and [`slice`][String.prototype.slice] to extract the text from each element into an array.

We add this as an event listener on the [`onbeforeunload`][onbeforeunload] event.

[onbeforeunload]: https://developer.mozilla.org/en-US/docs/Web/API/WindowEventHandlers/onbeforeunload "beforeunload event - MDN"
[Array.prototype.map]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/map "Array.prototype.map - MDN"
[String.prototype.slice]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/slice "String.prototype.slice - MDN"
[textContent]: https://developer.mozilla.org/en-US/docs/Web/API/Node/textContent "Node.textContent - MDN"
[spread]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Spread_syntax "spread syntax - MDN"

-----

## Reviewing the `save()` function

We did a lot in those few lines of code.
Lets review what happened.

Note that [`Node.textContent`][textContent] returns the concatenation of the [`textContent`][textContent] of every child node. So we get an extra 'x' from the delete button concatenated to the end of each item.

 - We get a [`NodeList`][nodeList] by calling [`childNodes`][childNodes] (`<li>` elements)
 - We convert it to an array of nodes using the [`spread`][spread] operator
 - We extract the [`textContent`][textContent] of each item
 - We chop off the trailing "x" with [`slice`][String.prototype.slice]
 - We map these to a new `Array` using [`map`][Array.prototype.map]


[nodeList]: https://developer.mozilla.org/en-US/docs/Web/API/NodeList "nodeList - MDN"
[childNodes]: https://developer.mozilla.org/en-US/docs/Web/API/Node/childNodes "childNodes - MDN"
[Array.prototype.map]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/map "Array.prototype.map - MDN"
[String.prototype.slice]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/slice "String.prototype.slice - MDN"
[textContent]: https://developer.mozilla.org/en-US/docs/Web/API/Node/textContent "Node.textContent - MDN"
[spread]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Spread_syntax "spread syntax - MDN"

-----

## Loading the list

We now need to read the stored data back into the page when the page loads.

For this, we add an event listener to the [DOMContentLoaded][DOMContentLoaded] event. This event fires once the DOM is completely loaded so we can be sure the list element will be available to populate.

```Javascript
function load() {
  const shoppingList = localStorage.getItem('shopping-list');
  addList(shoppingList.split(','));
}
window.addEventListener('DOMContentLoaded', load);
```

The data comes from local storage as a comma-separated string.
We convert this to an array using the [`split`][split] method and pass the resultant array into our `addList()` function.

Now the list will be remembered even if we close the page and open it again.

[DOMContentLoaded]: https://developer.mozilla.org/en-US/docs/Web/API/Window/DOMContentLoaded_event "DOMContentLoaded event - MDN"
[split]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/split "String.prototype.split - MDN"
-----

## Upgrade the interface (1)

The list is nice and all but if you want to write a long list then you have to flip between using the keyboard to type and using the mouse to click. This is annoying and inefficient.

The following code adds a handler for the input element `keyup` event. The `keyup` event fires when a key is released.

```Javascript
newItem.addEventListener("keyup", ev => {
  if (ev.keyCode === 13) {
    addBtn.click();
  }
});
```

The handler is very simple. If the enter key (keyCode 13) is being released then we call `addBtn.click()` to trigger the previously defined event handler for adding an item.

So now it is possible to add multiple items to the list without leaving the keyboard.

-----

## Upgrade the interface (2)

Another potential improvement is to allow comma-separated values to be entered into the input and separated out into items on the list.

To do this we can adjust the `addBtn` event listener to call our existing `addList()` function.

```Javascript
addBtn.addEventListener('click', ev => {
  addList(newInput.value.split(','));
  newInput.value = null;
});
```

Try this by entering multiple items separated by commas.

-----

## Tidy up

Now we have a working system we will protect all our code inside a self-executing anonymous function.

```Javascript
(() => {
  // all existing code goes here
})()
```

This keeps all our variables cleanly outside of the global scope.

-----

# Challenges

The shopping list app is now fairly functional. However, there are a few scenarios where it could be frustrating to work with and a few possible improvements.

-----

## Multiple tabs

Think about what happens when the app is opened in two tabs simultaneously.

Try this:

1. Open the shopping list in a browser tab and add a few items
2. Open the shopping list in another tab, add a few more items and close the list.
3. Close the original tab.
4. Open the shopping list again.

What happened to your latest additions?

Try to implement an improvement to avoid this problem.

potential solutions:
 - allow a manual load/save option?
 - warn the user before editing the local storage?
 - work with the [`storage`][storageEvent] event?

[storageEvent]: https://developer.mozilla.org/en-US/docs/Web/API/Window/storage_event "storage event - MDN"

-----

## Multiple lists

If you have got this far then well done. This one is for experts only as it requires some fairly serious adaptations to the code. Though perhaps not as much as you might think.

Our list data are stored under the 'shopping-list' key in local storage.

Think about how you might allow for multiple shopping lists to be stored and managed.

What user interface changes would be required?

Try refactoring the code to allow the user to create and manage multiple named lists.
