## Timing
```javascript
let before = performance.now()
await fetch("//mail.com/search?q=foo")
let request_time = performance.now() - before
```
## Size

Some times considered a vulnerability by browsers. Current public mechanism to learn size of cross-site requests is [with Flash](http://api.ma.la/redirect_or_not/).
## Frame Count
```javascript
let win /*Any Window reference, either iframes, opener, or open()*/;
win.frames.length;
```
## History Length
```javascript
history.length; // leaks if there was a javascript/meta-refresh redirect
```
## Network Requests
The number of HTTP requests made by another site can be calculated using the network pool: http://crbug.com/843157 (working as intended).

## XSS Auditor
If a given page has any scripts, and if the XSS auditor can be detected, then one can figure out the presence of a specific script, or form. See [here](Links#annex-xss-filters-information-leaks) for more details.