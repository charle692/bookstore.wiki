# Bookstore Wiki

This is a list of features that will need to be done before deployment.
It is by no means complete, features will be added and dropped as seen fit. 

## Views
- Add a book (Backend: If a book with this isbn already exists, just up the quantity. Don't search for book cover and information again.)
- Modify book - Complete, Might need to add more fields.
- Remove book - Complete. 
- View all books - Complete. 
- Checkout cart view
- login view - Complete
- Help view
- Might need to add the Czech language

## Gems and 3rd party APIs
- Paypal or Stipe not decided yet
- LibraryThing for covers
- ISBNdb for book information


## Active Record
- Add necessary attributes to the book table

## Styling
- Styling needed for all of the views

## Book Cashing
- When a new book is added search LibraryThing for a cover. 
- Also when a new book is added, search ISBNdb for book information. Cache the information into the database.
- Need to work on a solution for when either a cover or book information can't be found. This then needs to be added manually.  
