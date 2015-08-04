# API Book Service
## Part Eight: [Display Item Details](http://www.asp.net/web-api/overview/data/using-web-api-with-entity-framework/part-8)


**1. What ko function manages the details binding?**
* The `getBookDetail` function manages details binding

**2. How does the code know whether or not to display details?**
* The code knows whether or not to display the details for several reasons:
      * The `data-bind="click: $parent.getBookDetail"` element that I added to the <a> (hyperlink) element in the View model binds the click handler to the hyperlink. 
      * Including the `<!-- ko -->` syntax allows us to use Knockout binding outside of a Document Object Model.
      * Adding `if` to the binding code in `<!-- ko if:detail() -->`, before the Details table block of code, ensures that the section of markup will only be displayed if the `detail` is not null.

**3. When does the application load the book details? What action triggers the loading?**
*  
*  