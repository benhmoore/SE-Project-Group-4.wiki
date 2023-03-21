## User Story Task Breakdowns

## Users should be able to log in and log out to perform actions and preserve security. (#1-4)

1. Create a login form/survey. 
2. Implement a validation function that checks if log-in inputs are available and accurate.
* If the inputs are incorrect, display an invalid login message and return to the login form. 
* If the inputs are correct, save the login status and continue 
3. Display adjusted UI to accommodate user settings/data.


## Buyers Should be able to Browse for Products (#5)

1. Create a search bar component.
2. Implement a search function that takes in keywords and other criteria.
3. Implement search filters and sorting options (e.g. price, number of sales).
4. Display search results in a list view, including product images, names, and prices.
5. Implement pagination for search results.
6. Create product detail pages, accessible from the search results list, listing product images, attributes, price, and calls to action for adding to cart.


## Buyers Should be able to Compare Products (#6)

1. Create a compare button component on product detail pages and search results.
2. Implement a function that allows users to select multiple products to compare (up to two).
3. Implement a compare function that takes in the selected products.
4. Display the compared products in a side-by-side view, highlighting differences in price and attributes.


## Buyers Should be able to Purchase Products (#7)

1. Create a shopping cart component.
2. Implement an add-to-cart function that adds products to the shopping cart.
3. Display the shopping cart with product details, quantities, and a subtotal.
4. Allow users to modify the quantity of products or remove them from the cart.
5. Implement a checkout function that takes the user to the order confirmation page.
6. Create an order confirmation page that collects shipping information, billing information, and payment method.
7. Implement payment processing and order confirmation.


## Buyers Should be able to Return Products (#8)

1. Create a "Previous Orders" page that lists the user's past purchases.
2. Display a return button component next to eligible products in the "My Orders" page.
3. Implement a return function that takes in the product to be returned and the reason for the return.
4. Display a confirmation message after the return function is executed, with instructions and a return label.


