## OAuth
1. allows users to access websites by verifying identity with a third party (Google, Facebook, Microsoft, etc.)
2. Steps
- application opens login window
- user consents
- remote service contacts user with code
- code gets exchange for token
- after retrieving token, application can contact remote service to verify user identity
3. token = user

## Access Code
1. needs <a> tag
2. passes following through query string:
- response_type=code indicates that your server wants to receive an authorization code
- client_id=<your client id> tells the authorization server which app the user is granting access to
- redirect_uri=<your redirect uri> tells the auth server which server endpoint to redirect to
- scope=<list of scopes> tells the auth server what you want the user to give access to
- state=<anything you want> a place where you can store info to pass to your server if you want

Access Token
1. authorization server will redirect to a redirect uri callback with a code
2. code can be exchange for token with a post request by providing the following:
- grant_type=authorization_code
- code=<the code your received
- redirect_uri=REDIRECT_URI must be same as the redirect URI your client provided
- client_id=<your client id> tells the authorization server which application is making the requests
- client_secret=<your client secret> authenticates that the application making the request is the application registered with the client_id
- Once you get an access token, you can use it to make API calls to the service on behalf of that user