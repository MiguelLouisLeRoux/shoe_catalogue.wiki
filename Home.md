# Welcome to Lubobalo's Shoe Catalogue!
This in essence is an e-commerce web page project which entails the online process of buying and managing stock (sneakers). 

## The overall project consists of the three following sections:

### Section 1: The shoe catalogue web page.
Here users should be able to:
* Search for a particular pair or style of sneakers based upon three search filtering options, namely: brand; colour; and size.  
* Add selected shoes to a shopping cart.  
* Remove selected shoes from the cart.  
* Check out the items in the cart.  

The web page application should be able to:    
* Increment the cart total cost when an item is added to the cart.  
* Decrement the cart total cost when an item is removed from the cart.  
* Increment an item's quantity value when it has been added to the cart more than once.  
* Decrement an item's stock value when it has been added to the cart. 
* Add a stock value of 'Out of stock' when last item has been added to the cart (when stock value is on one and then added to the cart).   
* Decrement an item's quantity value when it is removed from the cart.  
* Increment an item's stock value when it is removed from the cart.  
* Remove an item from the cart when its quantity value is on one.  
* Empty cart and reset total cost in cart to zero when 'check out' button is clicked.  
* Remove all items with a stock value of 'Out of stock' from the catalogue when it has been checked out in the cart.  

### Section 2: The user-support web page.  
This web page application enables the user admin (Lubobalo) to manage the stock of the sneakers displayed in the catalogue page. 
 
Here, the user admin should be able to:  
* View all items that are sold out (items with a stock value of 'Out of stock' that has been removed from the catalogue upon check out).  
* Update the stock value of all sold out items (reset a stock value for these items).  
* Add the sold out item with the updated stock value back into the catalogue.  
* Preview new items by filling in the details of the new item in the appropriate input areas before adding it to be displayed in the catalogue. 
* Add new items into the catalogue. 

The web page application should be able to:  
* Prevent the stock input values from accepting values less than one.  
* Prevent user from previewing a new item without filling in the appropriate details of the item (e.g. an image link; brand; colour; size; and a unique item id tag).  
* Keep track of all existing items' unique id tag; hereby preventing the user from utilising the same item id tag more than once. 
* Prevent the user from adding a new item to the catalogue without previewing it first.  

### Section 3: Unit testing code.  

This section entails the unit testing of the logic for the project; which in itself consists of the following:  

* Section for testing the filtering of shoes (according to size, colour, and brand).  
* Section for testing the interaction between the catalogue and the cart sections.  
* Section for testing the user support logic.  
* Section for testing and the returning of error messages (e.g. check if input areas has been filled in using the correct format examples; check if a unique shoe id tag has been entered).  




 
