## Lab 08 changes from lab 07
- separate routes folder with separate files handling products and categories
- server.js calling these routes rather than having definitions all in one server.js file

## General Path:
```
index.js - Entry Point
server.js - Hub, Exported Server
models/categories.js, etc - Data Models
routes/categories.js, etc - Routers and Handlers
```