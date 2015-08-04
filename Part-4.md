###Part 4: Handling Entity Relations

http://www.asp.net/web-api/overview/data/using-web-api-with-entity-framework/part-4

**Lab questions:**

**Q1:** Describe how you display SQL queries in the debug console.

**A1:** The statement "this.Database.Log = s => System.Diagnostics.Debug.WriteLine(s);" in the BookServiceContext class causes the database log to be bound to the system diagnostic output in Visual Studio.  Once it is added, the trace logs will be output to the debug console.

**Q2:** What method controls if related entities are loaded?

**A2:** The **System.Data.Entity.Include** method when present will direct eager loading, aka will cause a related/referenced entry to be loaded.  Alternatively, making the navigation property virtual will cause lazy loading to be utilized, in which related entities will only be loaded when it is dereferenced.

**Q3:** What Columns are used to create relationships between tables?

**A3:** 

**Q4:** How does Entity Framework map key relationships? What are the Model object properties?

**A4:** Model objects can have foreign keys as properties.  A foreign key is a key (id or reference number) to another database entry, either in the same table or another table.  In this project, we link books to authors, and (temporarily, because in the current project this causes serialization problems) authors to books.

**Q5:** What problems are caused by Circular References?

**A5:** The scaffolded database interface methods do not handle circular references natively, becasue the query language attempts to serialize (make linear or one-way) the data queries, but entities that also reference the entities that reference them causes the data structure graph to be circular (have a cycle).  It is possible to handle this issue by either using data transfer objects (DTOs) or by changing the way that the formatters (either jSon or XML) be able to handle the data graph cycle.  In the next section of the lab, we will explore DTOs, in part because they have other virtues besides helping to handle circular references.