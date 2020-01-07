Things I learned from readings:
- Caps for first or last in listing or importance (i.e. README.md on GitHub)
- npm init or init -y to automate package.json file creation
- tests: install jest and eslint, npm  test (run test suite once), npm run test-watch (continually test code changes)

## package.json contents (maybe IMPORTANT?!)
```
  ...
  "scripts": {
    "start": "node index.js",
    "lint": "eslint **/*.js",
    "test": "jest --verbose --coverage",
    "test-watch": "jest --watchAll --verbose --coverage"
  },
  ...
```

## GitHub Actions (IMPORTANT)
- configure actions with rule file (.yml)

Example .yml:

```
name: Node CI

on: [push,pull_request]

jobs:
  build:

    runs-on: ubuntu-latest

    strategy:
      matrix:
        node-version: [10.x]

    steps:
    - uses: actions/checkout@v1
    - name: Use Node.js $
      uses: actions/setup-node@v1
      with:
        node-version: $
    - name: npm install, build, and test
      run: |
        npm ci
        npm run build --if-present
        npm test
      env:
        CI: true
```

