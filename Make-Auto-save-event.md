First we need `getContentData` function; If you didn't set `let editor = dragonEditor.init()` add that please.
```js
let minute = 10;
setInterval(async function(){
  let editorData = editor.getContentData();
  let yourData = new FormData(form);
  yourData.append('contents', editorData);

  let result = await fetch(yourURL, {
    'method' : 'POST',
    'body' : yourData
  }).then(response => {
    if (response.ok) return response.json();
    throw new Error('Network response was not ok.')
  );
  // your wrok
}, (60 * 1000) * minute);
```
