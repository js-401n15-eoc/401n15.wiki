Callbacks were a little bit confusing. It seems to be a bastardized version of recursion that goes both directions. Here was my implementation of callback hell:

```
// using callbacks
let editHelper = (err, filePath) => {
  if (err) { throw err; }
  console.log('2: Received file path: ', filePath);
  reader.readerWithCallback(filePath, (err, data) => {
    if (err) { throw err; }
    console.log('Callback from fs read:', data);
    console.log('Current marital status:', data.married);
    writer.writerWithCallback(filePath, data, personRules, (innerErr, innerData) => {
      if (innerErr) { throw innerErr; }
      console.log('Callback from fs write', innerData);
      console.log(`Changed marital status to ${innerData.married}`);
    });
  });
};

```
In reader.js
```
const readerWithCallback = (file, callback) => {
  fs.readFile(file, (err, data) => {
    if (err) {
      callback(err);
    } else {
      const jsonObj = JSON.parse(data);
      callback(undefined, jsonObj);
    }
  });
};
```

The first callback "portal" goes to reader.readerWithCallback. When debugging, I'll see that my code goes into the function in the reader.js file. Instead of a return statement, callback() is called (ha) with the appropriate parameters. If there is an error, an error will be passed. Otherwise, data will be passed. 

Since err is the first input, JS lets you do enter that first withotu entering the second value (data). Hence, the callback is one of the following:
callback(err)
callback(undefined, jsonObj);

I think of callbacks and hopping back through the "portal" (going back from the reader.js to the edit-file.js) with either the error or the data.

Promises do something similar but with resolve() or reject() portals instead of callback() portals.