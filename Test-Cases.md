## Test Case 1 - Add product to shopping cart
* Steps: Add a product to an empty shopping cart
* Results: Product has been added to shopping cart

## Test Case 2 - Remove product from shopping cart
* Steps: Verify shopping cart contains one product. Remove product from shopping cart.
* Results: Shopping cart is empty

## Test Case 3 - Add multiple products to shopping cart
* Steps: Add two of one product, one of another product, and one of another product to the shopping cart.
* Results: Four products are in the shopping cart.

## Test Case 4 - Remove some products from shopping cart of multiple products
* Steps: Remove one of the duplicate products and one of the single products
* Results: Two products are in the shopping cart

## Test Case 5 - Verify order total for one product
* Steps: Complete an order with one product in the shopping cart
* Results: Verify order total is product price plus shipping cost

## Test Case 6 - Verify order total for multiple product
* Steps: Complete an order with multiple products
* Results: Verify order total is product price subtotal plus shipping cost

## Test Case 7 - View all previous orders
* Steps: Request all previous orders
* Results: All previous orders are available to view

## Test Case 8 - View last five previous orders
* Steps: Request previous five orders
* Results: Previous five orders are available to view

## Test Case 9 - View first five previous orders
* Steps: Request first five previous orders
* Results: First five orders are available to view

## Test Case 10 - Place order with empty shopping cart
* Steps: Attempt to place order with no products in the shopping cart
* Results: Order is not placed due to empty shopping cart

## Test Case 11 - Update product quantity to less than zero
* Steps: Attempt to remove more products from shopping cart than have been added
* Results: A shopping cart cannot have fewer than zero products

## Test Case 12 - Place an order
* Steps: Complete an order
* Results: Shopping cart is cleared and order is placed in database