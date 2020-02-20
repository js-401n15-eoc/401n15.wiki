## Bearer Authentication
- need basic authentication or OAuth after `signin` attempt
- uses token for continuous authentication instead of continually sending username + password over the internet
- server can decode a bearer token received from a client, inspect JSON object, look up appropriate account, and re-authenticate user

Basic example:
```
app.get('/somethingsecret', bearerToken, (req,res) => {
  res.status(200).send('secret sauce');
});

function bearerToken( req, res, next ) {
  let token = req.headers.authorization.split(' ').pop();
  try {
    if ( tokenIsValid(token) ) { next(); }
  }
  catch(e) { next("Invalid Token") }
}

function tokenIsValid(token) {
  let parsedToken = jwt.verify(token, SECRETKEY);
  return Users.find(parsedToken.id);
}
```

## JSON Web Tokens
- open standard that defines a compact and self-contained way for securely transmitting information between parties (servers, clients, etc.) as a JSON object
- used for authorization (used in subsequent requests after logged in) and information exchange (securely transmit information)

 
