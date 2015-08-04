# API Book Service
## Part Seven: [View Model Creation](http://www.asp.net/web-api/overview/data/using-web-api-with-entity-framework/part-7)


**1. What attribute makes a one way data binding?**
* The `data-bind` attribute makes a one way data binding. This attribute links the HTML to the view model. 
* EX: `data-bind="text: AuthorName"` would create a one way link for the views to know to display the `AuthorName` property from the `View` model, as plain text in HTML. 

**2. What attribute creates a list of elements?**
* The HTML `<ul></ul>` or `<ol></ol>` HTML attributes generate a list of elements to display. 
* In this program we combine standard HTML and the Knockout.js (which just loves databases) library to go through and create a separate `<li></li>` `"foreach: books"` in our database. 

**3. What URL does the JavaScript use to load the data from the server? What method is called in your server code?**
*  In `app.js`, on line 6, where `var booksUri = '/api/books/';`
*  The method called in the `app.js` client code to use the data from the server, is the `GET` method on line 22.