# API Book Service
## Part Three: [Use Code First Migrations to Seed the Database](http://www.asp.net/web-api/overview/data/using-web-api-with-entity-framework/part-3)


**1. What are the names of your controller methods?**
* GetAuthors(), GetAuthor(),PutAuthor(), PostAuthor(), DeleteAuthor, Dispose & AuthorsExist

**2. How many tables will your database contain?**
* This database will have 2 tables: Author & Book.

**3. What model types did you create, and what do they store?**
* I manually created two Models and the Entity Framework generated a third Model for me. The two Models I added were the Author.cs Model & Book.cs Model. The Model that was automatically when the generated is the BookServiceContext.cs.

