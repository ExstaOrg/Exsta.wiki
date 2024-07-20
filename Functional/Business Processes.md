# Business Processes

This page will contain all of the business processes and an elaboration on its steps. It is intended for developers to use as a reference point while they implement functionality.

# User/Customer

## Register User

When a user wants to purchase items from the webshop, they first need to register an account. This flow will faciliatate this process, allowing users to register using an email address and a password.

[[/images/Functional/Business-Processes/User/RegisterUser.png]]

### Steps

1. The user is first prompted with a simple email form, upon entering the email the next action depends on whether that email is registered to an existing user or not:
   1. If the user exists, send an email informing the user that someone tried registering with their email account. They can either reset their password or ignore the email if it wasn't them.
   2. If the user did not exist, send an email with a link to a registration form.
2. Once the user enters the requested information in the registration form, it must be validated:
   1.  Password must be longer than 7 characters, and is not allowed to consist of characters of one type (not all lower- or uppercase letters, not all numbers, etc.).
   2.  Should include a password strength indicator.
   3.  If the information is invalid, reset the password field and allow the user to fix any issues. 
3. Once all information has been verified, the password should be salted and hashed. Use [this](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) link as a guideline for the necessary protection.

Because the user has proven their access to the email account in step 1, no further confirmation is needed. 

## Login User

When a user wants to access their account, they must log in by providing their email address and password.

[[/images/Functional/Business-Processes/User/LoginUser.png]]

### Steps

1. The user enters the required information into the form.
2. The information must be validated, is it a valid email address? This step is also meant to prevent injection attacks.
3. Check if the entered email address is registered as a user. If not, display an error informing the user that either the password or email address was incorrect.
4. Check if the entered password matches the (peppered + salted) password in the database. If not, display the **same error message** as in the previous step.
5. Generate and store the user session token.

## Browse/Search products

When a user wants to search for products, they can do so via the search bar.

[[/images/Functional/Business-Processes/User/BrowseProducts.png]]

## Manage products in cart

When a user

[[/images/Functional/Business-Processes/User/ManageProductsInCart.png]]

## Purchase products in cart

[[/images/Functional/Business-Processes/User/PurchaseProductsInCart.png]]

## Edit customer details

[[/images/Functional/Business-Processes/User/EditCustomerDetails.png]]

## Review product

[[/images/Functional/Business-Processes/User/ReviewProduct.png]]

## Track order status

[[/images/Functional/Business-Processes/User/TrackOrderStatus.png]]

# System

