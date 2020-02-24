# impress-wiki API

The API for the system is via the url query parameters.

```javascript
let params = new URLSearchParams(location.search);
const defaults = {
  'user': 'ggstuart',
  'repo': 'impress-wiki',
  'file': 'Home'
}

for (const property in defaults) {
  if(!params.has(property)) {
    params.set(property, defaults[property])
  }
}

const root = `https://raw.githubusercontent.com/wiki/${params.get("user")}/${params.get("repo")}`
const url = `${root}/${params.get("file")}.md`;
```

-----

# Basic approach

We convert a url into a list of markdown strings using `loadMultiple`.
Each markdown string is appended into the impress presentation.
Once complete, we dispatch a custom `MarkdownPrepared` event which triggers any post processing.

```JavaScript
const slides = document.querySelector("#impress");

function init() {
  fetch(url).then(function(response) {
    return response.text();
  }).then(loadMultiple).then(function(mds) {
    for(let md of mds) {
      const div = markdownSection(md);
      slides.appendChild(div);
    }
    let event = new Event('MarkdownPrepared');
    window.dispatchEvent(event);
  }).catch(function(err) {
    console.log("Fetch Error: ", err);
  });
}
```

-----

# loadMultiple function

This is where the 'protocol' is defined.
It allows for a line-separated list of links to be added at the end of a file.
I want to make this recursive.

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
