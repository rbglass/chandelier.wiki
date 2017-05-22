[__babel__](https://babeljs.io/) -  In our case, transpiles ES6 and JSX code to JS.
```
babel srcFile
```
---
[__browserify__](http://browserify.org/) - lets you use the CommonJS `require` pattern in your frontend JS.
Trundles recursively through your 'requires', starting from an entry point, and outputs a single bundle of js containing all your code. Ask for that file in your HTML page, and you'll be good to go.
```
browserify srcFile -o destFile
```
---
[__watchify__](https://www.npmjs.com/package/watchify) - browserify, but smarter. Only rebundles the changed parts of your
code. Watches your entry point for any changes and rebundles incrementally when it sees them.
```
watchify srcFile -o destFile
```
---
[__babelify__](https://www.npmjs.com/package/babelify) - Babel transform for browserify.
```
browserify -t babelify srcFile -o destFile
watchify -t babelify srcFile -o destFile
```
---
[__live-reload__](https://www.npmjs.com/package/live-reload) - watches a directory for changes, and refreshes any HTML page currently open with a script tag pointing to the server.
```
live-reload watchPath --port 9081
```
---
[__eslint__](http://eslint.org/) - lint your tings

---
[__Mocha__](http://mochajs.org/) - test framework for front- and back-end.

---
[__JSDom__](https://github.com/tmpvar/jsdom) - dom simulation for testing

---
[__rewire__](https://github.com/jhnns/rewire) - lets us access/set private variables in modules. Used for testing flux stores

---
[__sinon__](http://sinonjs.org/) - mocking, stubbing and spying tools for testing

---
[__istanbul__](https://github.com/gotwarlost/istanbul) - test coverage

---
