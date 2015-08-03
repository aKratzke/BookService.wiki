# API Book Service
## Part Three: [Use Code First Migrations to Seed the Database](http://www.asp.net/web-api/overview/data/using-web-api-with-entity-framework/part-3)


**1. What class handles seeding the database?**
* Migrations > Configuration.cs

**2. What method do you use to add initial data?**
* The Seed method

**3. How do you make sure you don’t add the data twice?**
* The AddOrUpdate method checks to see if the information exists already. If it does, the information is updated, if not, the information is added. 
