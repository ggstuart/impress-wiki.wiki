# Test

This is a test file which demonstrates syntax highlighting.

On the next slide there is some code, written in github markdown.

-----

```JavaScript
async function loadMultiple(text) {
  const pattern = /=====wiki-links=====/i
  let links;
  [text, links] = text.split(pattern);
  if(links) {
    links = links.trim().split("\n");
  } else {
    links = [];
  }
  const promises = links.map(loadFile);
  return Promise.all([text].concat(promises));
}
```
