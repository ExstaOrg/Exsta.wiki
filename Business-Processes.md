# Business Processes

This page will contain all of the business processes and an elaboration on its steps. It is intended for developers to use as a reference point while they implement functionality.

# User/Customer

## Register User

When a user wants to purchase items from the webshop, they first need to register an account. This flow will facilatate this process, allowing users to register using an email address and a password.

[[/images/Functional/Business-Processes/User/RegisterUser.png]]

### Steps

1. The user is first prompted with a simple email form, upon entering the email the next action depends on whether that email is registered to an existing user or not:
   1. If the user exists, send an email informing the user that someone tried registering with their email account. They can either reset their password or ignore the email if it wasn't them.
   2. If the user did not exist, send an email with a link to a registration form. This form expires after 24 hours.
2. Once the user enters the requested information in the registration form, it must be validated:
   1.  Password must be longer than 7 characters, and is not allowed to consist of characters of one type (not all lower- or uppercase letters, not all numbers, etc.).
   2.  Should include a password strength indicator.
   3.  If the information is invalid, reset the password field and allow the user to fix any issues. 
3. Once all information has been verified, the password should be salted and hashed. Use [this](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) link as a guideline for the necessary protection.

Because the user has proven their access to the email account in step 1, no further confirmation is needed. 

### Screen designs

To got to this page user first arrives at the home screen and then needs to head to the login page displayed a little below.

[[/images/Functional/Use-Case-Screen-Designs/User/Home.png]]

[[/images/Functional/Use-Case-Screen-Designs/User/Register.png]]

## Login User

When a user wants to access their account, they must log in by providing their email address and password.

[[/images/Functional/Business-Processes/User/LoginUser.png]]

### Steps

1. The user enters the required information into the form.
2. The information must be validated, is it a valid email address? This step is also meant to prevent injection attacks.
3. Check if the entered email address is registered as a user. If not, display an error informing the user that either the password or email address was incorrect.
4. Check if the entered password matches the (peppered + salted) password in the database. If not, display the **same error message** as in the previous step.
5. Generate and store the user session token.

### Screen designs

This is also the screen where the customer heads to when they want to create a new account.

[[/images/Functional/Use-Case-Screen-Designs/User/Login.png]]

## Browse/Search products

When a user wants to search for products, they can do so via the search bar.

[[/images/Functional/Business-Processes/User/BrowseProducts.png]]

### Steps

1. The user opens the home page and selects the search bar to input search criteria.
2. Once the user submits the query, search for products that fit that query:
   1. If there are products found, display them.
   2. If there are no products found, display an error informing the user of that.
3. User can then interact with the individual items, clicking on them to browse to the product page.

### Screen Designs

Searching products contains multiple parts.

1. Go to the browse page where featured items are displayed as well as different catagories to search for something more specific.
2. The customer can use the search function to find specific product and get a small preview of found results.
3. Customer can get a more detailed overview of all found results.
4. Customer is able to go to detail page of a specific product by clicking on it.

#1

[[/images/Functional/Use-Case-Screen-Designs/User/BrowseProducts.png]]

#2

[[/images/Functional/Use-Case-Screen-Designs/User/SearchProductsP1.png]]

#3

[[/images/Functional/Use-Case-Screen-Designs/User/SearchProductsP2.png]]

#4

[[/images/Functional/Use-Case-Screen-Designs/User/ProductDetail.png]]

## Manage products in cart

When a user wants to change the amount of items in their cart, they can do so via the cart page/pop-up.

[[/images/Functional/Business-Processes/User/ManageProductsInCart.png]]

### Steps

1. The user clicks on the cart icon to open it.
2. The user can adjust the number of items or remove an item entirely.
3. The user can apply a discount code to the cart if they wish.
4. Once an item has been adjusted or a discount has been applied, the system must recalculate the total price.

### Screen Designs

[[/images/Functional/Use-Case-Screen-Designs/User/ViewCart.png]]

## Purchase products in cart

When a user wants to purchase the items in their cart, they can do so via the cart page/pop-up.

[[/images/Functional/Business-Processes/User/PurchaseProductsInCart.png]]

### Steps

1. The user clicks on the 'Place Order' button at the bottom of the cart.
2. They enter shipping/billing information, if necessary. Otherwise verify that the stored information is correct.
3. Allow the user to review their order by providing an overview of which items are being purchased and to which address it is being shipped and/or billed.
4. Once the user is ready to proceed, they confirm they want to purchase the items by clicking on a button.
5. Send the payment request to the third party payment service. There are two options for what happens after this:
   1. The payment is succesful: Send an order confirmation to the user, update inventory and generate a shipping request on the shipper service.
   2. The payment is denied: Send the user back to the order payment page and allow them to try again.
6. If a payment is not successful on an order within 24 hours, it is cancelled.

### Screen Designs

#1

[[/images/Functional/Use-Case-Screen-Designs/User/PurchaseProductP1.png]]

#2

[[/images/Functional/Use-Case-Screen-Designs/User/PurchaseProductP2.png]]
d  
## Edit customer details

When a user wants to edit their account details, they can do so on their account page.

[[/images/Functional/Business-Processes/User/EditCustomerDetails.png]]

### Steps

1. The user accesses their account details page.
2. They edit details they wish to change.
3. They click on a 'Save' button, and the input is validated:
   1. If valid, save changes and send an email letting the user know they changed their account details.
   2. If not valid, prompt the user with an error informing them which field(s) had/have which issue(s).

### Screen Designs

#1

[[/images/Functional/Use-Case-Screen-Designs/User/AccountPageP1.png]]

#2

[[/images/Functional/Use-Case-Screen-Designs/User/AccountPageP2.png]]

#3

[[/images/Functional/Use-Case-Screen-Designs/User/AccountPageP3.png]]

## Review product

When a user wants to leave a review, they can do so on the product page.

[[/images/Functional/Business-Processes/User/ReviewProduct.png]]

### Steps

1. The user accesses the product they wish to leave a review on (they can only review products that their account has ordered).
2. They select the number of stars they wish to rate the product (1 up to 5), then they write a text of up to 250 characters to add to the review. After this they publish the review.
3. An admin can then read the review and either approve or deny it, depending on whether it follows guidelines:
   1. If approved, the review is made public.
   2. If denied, the user can edit the review to make it meet guidelines.

### Screen Designs

[[/images/Functional/Use-Case-Screen-Designs/User/ReviewOrder.png]]

## Track order status

When users want to see the status of their order, they can see that by accessing the order in their order history.

[[/images/Functional/Business-Processes/User/TrackOrderStatus.png]]

### Steps

1. The user accesses the order they wish to check.
2. The system retrieves the current order status from the database, this should be updated live as the shipment service processes the shipment.
3. Whenever an updte to the order is confirmed, send a notification to the user.

### Screen Designs

In order for the customer to see the order status of an order they must be able to see an overview of all the orders they placed as well, be it fufilled or not.

#1
[[/images/Functional/Use-Case-Screen-Designs/User/ViewOrders.png]]
#2

[[/images/Functional/Use-Case-Screen-Designs/User/PurchaseProductP3_OrderStatus.png]]

# System

