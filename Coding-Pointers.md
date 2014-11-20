* Add absolute path prefix to all hrefs. This avoids misdirection on inner pages.
`<a href='/login.php'>` instead of `<a href='login.php'>` when written inside a page whose URL is http://example.org/articles/my-favorite-article

    _Question from Karl: Is the right policy to **always** use absolute path prefixes, or is it instead that we should think in every case whether absolute or relative is better?  There are cases where a relative path is appropriate, for example certain references that are similar between sub-sites, e.g., "header.php" is meaningful within every sub-site, and is different from "/header.php".  I think maybe the real policy should be "Always choose absolute vs relative path references for a reason -- never make the choice accidentally or unconsciously, and if there is no clear reason to use relative, then use absolute."  Would like to know others' thoughts on this, though._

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
