# Features
This Book-page will provide complete details about the book.They are:
* Title
* Author        
* Publication year
* ISBN number    
* Reviews

# Front end
* When a user has logged-in search bar will be shown.User will search a book with title or author or ISBN.
* When users click on a book from the results of the search page, they should be taken to this book page which gives 
  complete details.
* The flow is from 'search-page' to 'Book-page'.
* Along with the details a 'review' button is given for each book. User can review the book from 1 to 5 scale.
* This review will be posted to "/review" page.
* For this, we require "Book.html" file which will be given as a hyperlink in search file.
* By iterating through the data base, the specific hyperlink for the selected book can be given.
* So the user can see all the details of the book when they entered into this page.

# Data Base
For this we use "Book" database to provide the complete details of the book. The attributes of the table are:
* ISBN
* Title
* Author
* Year

# Server side