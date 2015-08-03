# API Book Service
## Part Four: [Handling Entity Relations](http://www.asp.net/web-api/overview/data/using-web-api-with-entity-framework/part-4)


**1. Describes how you display SQL queries in the debug console.**
* In `BookServiceContext()`, I wrote a lambda expression that 

**2. What method controls if related entities are loaded?**
* The `System.Data.Entity.Include` extension method is the method which controls the eager loading of reference information from another table. This is to say, that calling the `.Include` extension method will require the data string to return both the information from the primary requested database, along with the portion of an additional named database, in one trip. 

**3. What Columns are used to create relationships between tables?**
*  The `Books.AuthorID` and `Author.ID` columns in the `Books` and `Authors`, respectively, are used to create the relationship between tables. 

**4. How does Entity Framework map key relationships? What are the Model object properties?**
* 

**5. What problems are caused by Circular References?**
*  