###Part 7: Creating the View (UI)

http://www.asp.net/web-api/overview/data/using-web-api-with-entity-framework/part-7


**Lab questions**:

**Q1**: What attribute makes a one way data binding?

**A1**: "data-bind"


**Q2**: What attribute creates a list of elements?

**A2**: Inside the \<ul\> unordered list element, the data-bind foreach element causes there to be one \<li\> created for each of the data items so bound (books).


**Q3**: What URL does the JavaScript use to load the data from the server?  What method is called in your server code?

**A3**: A URL is one type of Uniform Resource Identifier (URI); the generic term for all types of names and addresses that refer to objects on the World Wide Web.  In the JavaScript (app.js), var booksUri = '/api/books/'; declares the URI (Universal Resource Identifier) for the api. The app calls its own method getAllBooks(); to query, which in turn calls GET at the URI for the API (booksUri, 'GET'), and that causes the GET method without an argument in the API controller (BooksController > GetBooks()) to be called and executed.

