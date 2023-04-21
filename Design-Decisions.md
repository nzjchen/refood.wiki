# Architectures

### Client-Server  
  - Backend is hosted on Nginx server.
  - The client will make RESTful API calls to the backend using the website to retrieve data.



### MVC
  - Backend uses MVC architecture
  - Each entity has a model.
  - Controllers handle API requests and what gets sent back to the user.  
  - Views are requests and responses, users can interact with the backend sending and recieving data using requests and responses.


# Detailed Design Decisions

### Product Catalogue ID

Story/AC in question: U15 - Product Catalogue, AC4.

We decided to allow business users to input their own product codes. This lets businesses have greater flexibility with their products as they may have codes with prefixes such as 'BIS-xxx' to group products together, or they may have codes that reflect the barcode of the item.

This is implemented in our system with a composite key of (business_id, product_id) to keep product ids unique to the business' catalogue.


### Product Image Saving
Story/AC in question: U16 - Product Images

The root location for the images of the products was to be placed in /media/images. In here we give each business their own folder to save images into, 'business_x' where x is their business ID.

We discussed what would be the best way to name the images, some of these options were to keep original image name, using the current date as the filename (e.g. 20211504-1.png), and using the business ID and product ID (e.g. if business was 1, and product ID was 'ABC-123': 1-ABC-123-1.png) - this solution was rejected due to our previous design decision to allow business users to generate their own product codes, and if they were to change then we have inaccurate image filenames.

The final solution was a simple design - numbering each image from 0 onwards (e.g. 0.png, 1.png, etc). If the integer was being used already, it will iterate up until there's a free space.


### Currency Conversion

When modifying a product or when adding a new one, currency input is converted from the user's base currency into USD. When viewing the product catalog, currency is then reconverted from USD to the user's currency. This was added in the case that users working at the same company may be in different location.  

As discussed during one of our weekly standups, Currency conversion was chosen to be done entirely in the front end to avoid complicating the program. In the case that products were added from different locations, conversions would have to have been done from a number of different countries in the back end which would quickly become complicated. This would violate the separation of concerns design principle.

The API used is a free version of currencyconverterapi.com which allows requests under 500 a day. For production, the API can be converted to the paid version to support more requests. An API was used over a static conversion rate (ie a simple text file) to provide correct and up to date information (the API refreshed every 60 minutes). 

### Consistent 
We retro-adapted user interface upgrades to later stories to give a consistent feel throughout the entire website. This adds value to the user because they will expect to encounter elements in the same way. Good UI design is the difference between a frustrating website and one our users will enjoy operating.

When tested by our lecturer after sprint 2, we noticed he struggled to find the add product button we placed in the navigation bar. This was inconsistent with regular website most of our users will be used to. Hence we have decided to change it during sprint 3.

### Business Inventory Bug

If the user is not logged in as a business admin, and views the webpage, they will not be able to add a new product. Consider the case where the user has book marked the inventory page or has can be copy, pasted the url in and is still logged in (via browser saved passwords). This would be very frustrating as there is no indication. Instead of making the url impossible to access, I have added an additional clause to the 400 backend error where it tells the user that they are not logged in as a business admin.  

### Product Lookup (U27)
After discussing with the PO, we had agreed upon a different implementation that what was given in the U27 user story. This affects AC1, AC2, and AC3. Originally the PO wanted a dropdown box of all of the available products to create an inventory entry from. Instead, we will implement the story in the same way how our business listings are created. The user will start by navigating to the product they want to add an inventory entry for in the product catalogue. By pressing the actions button on the product, they can then select the 'Add Inventory Entry' menu option to begin adding an entry. This will open a popup form, with the appropriate fields prefilled out using the existing product information. AC4 and AC5 will be implemented as outlined by the PO.
