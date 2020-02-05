## Express (quick reference cheat sheet)
1. General CRUD syntax:
- create: 

2. request object (req)
- parameters: app.get('/api/:thing..') -> grab the value of thing with req.params.thing
- query strings: http://server/route?ball=round -> grab "round" with req.query.ball
3. response object (res)
- sends data back to browser
- methods include send() and status()
- sends headers (cookies, status codes, etc.)

## Express Middleware
- functions that request goes through (think linked list)
- types: application and route

### Application Middleware
- error handling
- bringing in other routes
- applies defaults
- JSON, body and form parsing

### Route Middleware
- dealing with specific things
- examples: login status, IP, seen before

### Uses
- logging
- dynamic model loading
- browser, location, user specific content
- data transition, modeling, and preparation (pre-render)

## Testing
- use superagent to fake every API call (no need to actually start up the service) so that you're only testing the interface
- use mocks for services that you're not directly testing

