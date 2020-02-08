## Encoding vs. Encryption
- encoding allows for a 1 to 1 conversion for decoding later
- encryption should not openly allow for decryption (otherwise, you've been hacked)

## Cypher Algorithm
- takes data and a key to produce encrypted data
- can be decrypted later using the key

## Basic Authorization
- method to said a user name and password in an HTTP request
- joins user name and password with base64 encoding and places it after the string `Basic`
- result set to value of authorization header
- server decodes header to get back user name and password

Example:
```
let encoded = window.btoa('someusername:P@55w0rD!')
// c29tZXVzZXJuYW1lOlBANTV3MHJEIQ==

let decoded = window.atob('c29tZXVzZXJuYW1lOlBANTV3MHJEIQ==');
// someusername:P@55w0rD!

request({
  method: 'GET',
  url: 'https://api.example.com/login',
  headers: {
    Authorization: `Basic ${encoded}`,
  },
})
.then(handleLogin)
.catch(handleLoginError)
```

Node module version:
```
let base64 = require('base-64');

let string = 'someusername:P@55w0rD!';
let encoded = base64.encode(string); // c29tZXVzZXJuYW1lOlBANTV3MHJEIQ==
let decoded = base64.decode(encoded); // someusername:P@55w0rD!
```
