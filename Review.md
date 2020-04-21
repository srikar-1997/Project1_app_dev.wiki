# This is Review page
* Once user completed his login, and entered into the book page of book, user should be able to review the Book and also, user should be able to write a description(opinion) for that book.
* The Rating is based on the scale of 1 to 5.
* The review chance of a user for that particular book is one time.
* I will maintain a new table in the database in which the primary key will be the combo of both the username and ISBN number.
* From the session I will get the current user name and from the URL I will get the Book ISBN number. Based on both if the user makes any review I will update review rating column and description column.
* I will use flag column for that particular row if the user doesn't make any review then that particular column will have the value 0 or if the user makes any review then it will have the value 1.
* Before making him to review I will check the flag if the value is 0, I will allow him to make the review or else I will display the message like you have already reviewed.
* I will get the flag value by using query like this review.query.filter(and_(review.username == "username", review.ISBN == "ISBN").all()