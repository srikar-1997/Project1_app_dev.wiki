# This is Review page
* Once user completed his login, and entered into the book page of book, user should be able to review the Book by giving 
  rating and also, user should be able to write a description(opinion) for that book.
* The Rating is based on the scale of 1 to 5.
* The review chance of a user for that particular book is one time.
# FRONT-END
  * The front end of feature will have rating option and description box and submit button if the user hasn't reviewed 
    yet.
  * If the user completed his review then there will be his review.
  * Also there will be list of ratings given by different users.
# BACK-END
  * The route will be review route.
  * When the review button is pressed in book page then it will be routed to this route. 
  * I will fetch the whole data based on the Primary key.
  * When user rates and enter description and when user submit I will update the rate column and Description column and 
    set the flag to 1. 
  * From the session I will get the current user name and from the URL I will get the Book ISBN number. Based on both if 
    the user makes any review I will update review rating column and description column.
  * I will use flag column for that particular row if the user doesn't make any review then that particular column will 
    have the value 0 or if the user makes any review then it will have the value 1.
  * Before making him to review I will check the flag if the value is 0, I will allow him to make the review or else I 
    will display the message like you have already reviewed.
  * I will get the flag value by using query like this review.query.filter(and_(review.username == "username", review.ISBN 
     == "ISBN").all()
# About Data model:
  * I will maintain a new table in the database in which the primary key will be the combo of both the username and ISBN 
    number.
  * There will be relation with user model and books model.
  * The parameters in this model will be username, ISBN number, review rate, review description, flag.



