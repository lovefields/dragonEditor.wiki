First, we use `getContentData` function; If you didn't set `let editor = dragonEditor.init()` add that please.
```js
let minute = 10; // set minute
setInterval(async function(){
  let editorData = editor.getContentData(); // get dragonEditor content data
  let yourData = new FormData(form);
  yourData.append('contents', JSON.stringify(editorData));

  //ajax
  let result = await fetch(yourURL, {
    'method' : 'POST',
    'body' : yourData
  }).then(response => {
    if (response.ok) return response.json();
    throw new Error('Network response was not ok.')
  );
  // your work
}, (60 * 1000) * minute);
```
