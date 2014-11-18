* Add absolute path prefix to all hrefs. This avoids misdirection on inner pages.
`<a href='/login.php'>` instead of `<a href='login.php'>` when written inside a page whose URL is http://example.org/articles/my-favorite-article

* Include JS only at bottom of HTML page

* Do not write inline JS for click handlers

* Use [Immediately Invoked Function Expression](http://en.wikipedia.org/wiki/Immediately-invoked_function_expression) for writing jQuery code
```javascript
(function($){
 //your jQuery code here using $
 })(jQuery)
```
The $ symbol is used by many other JS libraries besides jQuery. By using the above you can ensure that there is never a conflict in the usage of $ symbol. 

* Use either jQuery or pure JS selectors on any page. Don't mix them in a single code file which decreases readability

* Don't use keybinding check for responding to 'enter' key press when filling forms. Use the `<form>` tag instead which automatically binds the enter key to submit action and add a JS handler for the submit event.