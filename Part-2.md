###Part 2: Adding Models and Controllers

http://www.asp.net/web-api/overview/data/using-web-api-with-entity-framework/part-2

**Lab questions**:

**Q1:** What are the names of your controller methods?

**A1:** AuthorsController: GetAuthors, GetAuthor, PutAuthor, PostAuthor, DeleteAuthor, and BooksController: GetBooks, GetBook, PutBook, PostBook, DeleteBook.  These represent two get methods (one gets an collection of all the items in each database table/model, the other gets an individual item by id), and update method, a create method, and a delete method for each model.

**Q2:** How many tables will your database contain?

**A2:** Two: Authors and Books

**Q3:** What model types did you create, and what do they store?

**A3:** The Author model class stores an ID and Name.  The Book model class stores Title, Year of publication, Price, and Genre, as well as a foreign key (for linking an Author database entry) and an Author property.
