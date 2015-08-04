###Part 4: Handling Entity Relations

http://www.asp.net/web-api/overview/data/using-web-api-with-entity-framework/part-4

**Lab questions**:

**Q1:** Describe how you display SQL queries in the debug console.

**A1:** The statement "this.Database.Log = s => System.Diagnostics.Debug.WriteLine(s);" in the BookServiceContext class causes the database log to be bound to the system diagnostic output in Visual Studio.  Once it is added, the trace logs will be output to the debug console.

**Q2:** What method controls if related entities are loaded?

**A2:** The **System.Data.Entity.Include** method when present will direct eager loading, aka will cause a related/referenced entry to be loaded.  Alternatively, making the navigation property virtual will cause lazy loading to be utilized, in which related entities will only be loaded when it is dereferenced.

**Q3:** What Columns are used to create relationships between tables?

**A3:** 

**Q4:** How does Entity Framework map key relationships? What are the Model object properties?

**A4:** 

**Q5:** What problems are caused by Circular References?

**A5:** 