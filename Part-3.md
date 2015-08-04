###Part 3: Seeding the Database

http://www.asp.net/web-api/overview/data/using-web-api-with-entity-framework/part-3

**Lab questions:**

**Q1:** What class handles seeding the database?

**A1:**  Configuration.Seed

**Q2:** What method do you use to add initial data?

**A2:** The AddOrUpdate method of the Seed class will either add or update information, depending on whether it already exists in the database.

**Q2:** How do you make sure you don’t add the data twice?

**A2:** The AddOrUpdate method is modeled to upsert (add if not present, update if already present) the data, which is what ensures the data is not duplicated when seeding is used.  
