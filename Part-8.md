###Part 8: Display Item Details

http://www.asp.net/web-api/overview/data/using-web-api-with-entity-framework/part-8

**Lab questions:**

**Q1**: What ko function manages the details binding?

**A1**: "data-bind"


**Q2**:How does the code know whether or not to display details?

**A2**: Whether one of the "Details" links has been clicked, which is detected when the data-bind href is called (<a href="#" data-bind="click: $parent.getBookDetail">Details</a>).


**Q3**: When does the application load the book details?

**A3**: Once the user has clicked a "Details" link, the view-model data-bind calls the getBookDetail method from its parent data element (the book that generated the data and the Detail link that was clicked), teh HTML generated in page is updated.  When that update of the html is generated, the statement (data-bind="click: $parent.getBookDetail") causes the getBookDetail javascript code to be called, and subsequently the conditional HTML will format and display the data returned.