# Welcome to the search page !!
This Search will provide complete details about the book.They are:
* Title
* Author        
* Publication year
* ISBN number    
* search bar


# Front end
* Once a user has logged in, they should be taken to a page where they can search for a book.
* Users should be able to type in the ISBN number of a book, the title of a book, or the author of a book.
* After performing the search, your website should display a list of possible matching results, or some sort of message if there were no matches.
* If the user typed in only part of a title, ISBN, or author name, your search page should find matches for those as well!
* First I should display all the books with all the details in the web page.
* I will create a search bar. I will filter the books according to the search and display only for what they search.
* If the search doesn't match with the books they I will display search not found.

# Data Base
For this we use "Book" database to provide the complete details of the book. The attributes of the table are:
* ISBN
* Title
* Author
* Year

# Server side
* The route is login user will redirect to search function.
* I will display all the books with some styles when the user logged in.
* I will create a search bar and return the search.
* I will check the searched key with the query if the key is present in the author,year,ISBN and title.
* If the search exists then I will display the matched books if not I will display that "No books found"
