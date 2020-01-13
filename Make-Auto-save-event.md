First we need `getContentData` function; If you didn't set `let editor = dragonEditor.init()` add that please.
```js
setInterval(async function(){
  let editorData = editor.getContentData();

  let result = await fetch(yourURL, {
    'method' : 'POST',
    'body' : yourData
  }).then(response => {
    if (response.ok) return response.json();
    throw new Error('Network response was not ok.')
  );
  // your wrok
}, (60 * 1000) * minit);
```
