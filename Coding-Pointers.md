* Use absolute paths for all hrefs in HTML files, to avoid misdirection on inner pages.

    Absolute paths remain valid even if the origin page URL is rewritten.  For example, http://amazon.com/products.php?cat=books is usually mapped to http://amazon.com/products/books, which is the URL that website visitors would see (good for SEO, user-friendly, etc).  Now suppose someone access the page via the long URL, and the page contains an AJAX call: `$.post( 'login.php', {name: 'jrandom, pass: 'password'} )`.   Because it uses a relative path, the call would actually go http://amazon.com/products/books/login.php, which would result in a 404 (because it should have gone to http://amazon.com/login.php instead).  If the AJAX call is written as `$.post( '/login.php', {name: 'jrandom, pass: 'password' } )`, then the request will always go to http://amazon.com/login.php no matter what URL it's coming from.

    Having a uniform policy also means that when we're debugging, we know exactly where to look.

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

* Remove commented out code. Use version control if you want to restore an older version.

* Git branch names should be all lower case with words separated by '-' . This spares confusion when working with multiple branches.

* DB Table names and column names should also follow the same guideline as git branch names.

        (QUESTION: Would it be better for DB table and column names to use "_" instead of "-",
        since in some contexts SQL treats "-" specially and extra quoting would be required?  -Karl)
        ah yes, that should be our approach :)

* Don't commit experimental code with debugging output. This makes it difficult to understand if the code is intended to be this way or was it accidentally committed. Review all code before committing. Use a third party application like [http://www.sourcetreeapp.com/](Source Tree (free)) outside of your IDE to review code.

        (QUESTION: Why the recommendation to use a third-party app outside of one's IDE
        to review code?  I just use `git diff`, personally, but most IDEs include review
        functionality anyway.  In other words, I understand the general recommendation to
        do a review before committing -- that makes total sense.  I'm just not quite sure
        I understand the specific recommendation in the last sentence.  -Karl)

        (Because we tend to overlook the changes when in the comfort of the IDE. A third party app forces me to look carefully line by line because there's no automatic syntax highlighting. Second being the sheer flexibility to work with the code changes. Eg: Sourcetree app provides a lot of goodies when reviewing/committing. Git Diff is also fine, the idea was to just use something that forces you to look line by line) 
* Code in the language of the domain. 
```php
class TRP { const ACCESS_SITE_ID = 6; } 
if($site_allowed === TRP::ACCESS_SITE_ID){ //authenticated }
``` 
        (QUESTION: Not sure what "code in the language of the domain" means here
        -- what are you trying to say?  -Karl)
        (http://books.google.co.in/books?id=sS7aPtrUuw4C&lpg=PP1&pg=PA22#v=onepage&q=Code%20in%20the%20language%20of%20the%20domain&f=false page 22 would make this very clear)
