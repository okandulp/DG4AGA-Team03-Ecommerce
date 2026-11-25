\# Week 7 - Test Record



\## Test 1: Homepage Visual Review



\- Expected Result: Homepage displays correctly.

\- Actual Result: Logo, navigation, images and product categories are visible.

\- Status: PASS (visual review only).



\## Evidence



\- screenshots/01-homepage.png

\- screenshots/02-homepage-categories.png



\## Observation



Find My Savings displays "Interactive quiz coming soon".

Quiz functionality not tested.



\## Safety



Read-only website review.

No application code or database records modified.

\## Test 2: Product Catalogue Review



\- Expected Result: Products, prices, images,

&#x20; stock quantities and filters are displayed.

\- Actual Result: Catalogue reports 65 products.

&#x20; Product details and filters are visible.

\- Status: PASS (visual review only).

\- Evidence: screenshots/03-product-catalogue.png

\- Observation: Potential product image mismatch

&#x20; on some insulation products.

\- AI model loading observed.

\- Filter functionality not yet tested.## Test 3: Category Filter



\- Expected Result: Selecting Lighting displays

&#x20; only lighting products.

\- Actual Result: Product count changed from

&#x20; 65 to 15. Visible products match Lighting.

\- Status: PASS for observed results.

\- Evidence: screenshots/04-category-filter.png

\- Limitation: Remaining products and reset

&#x20; functionality not yet verified.


## T07 - AI Search and Budget Validation

Expected Result:
AI search should return relevant products within
the requested budget and report zero matches
when no suitable products are available.

Actual Result:
- Under £10: Three relevant LED products returned
  at £8.92, £6.00 and £6.49.
- Under £1: Zero matching AI products returned.
- Retest performed after clearing normal filters.
- Standard product catalogue remained available.

Status: PASS

Evidence:
- screenshots/13-ai-search-under-10.png
- screenshots/14-ai-search-under-1.png
## T08 - Product Details Validation

Expected Result:
Product details should display the correct name,
price, stock, image, description and specifications.

Actual Result:
- Product: 5m Pile Tape Draught Seal - Grey.
- Price: £7.50.
- Stock: 6 available.
- Price and stock matched the catalogue.
- Product image and description were visible.
- Category: Heating & Insulation.
- Pack quantity: Pack of 1.
- Add to Basket button was visible.

Status: PASS (product details validation only).

Evidence:
- screenshots/15-product-details.png
## T09 - Basket Functionality and Price Validation

Expected Result:
- Products should be added to the basket correctly.
- Product quantities should update correctly.
- Basket contents should persist after page refresh.
- Subtotal, delivery charges and total should be calculated correctly.
- Products should be removable from the basket.

Actual Result:
- Adding the product increased the basket count to 1.
- Adding the same product again increased the count to 2.
- Basket count remained 2 after refreshing the page.
- Two items at £7.50 each produced a subtotal of £15.00.
- Delivery charge was £4.99, resulting in a total of £19.99.
- Decreasing the quantity to 1 updated the total to £12.49.
- Removing the product reduced the basket count to 0.
- The empty basket message displayed correctly.

Status: PASS (6/6 functional checks)

Evidence:
- screenshots/16-add-to-basket.png
- screenshots/17-basket-quantity.png
- screenshots/18-basket-persistence.png
- screenshots/19-basket-total.png
- screenshots/20-basket-quantity-decrease.png
- screenshots/21-basket-remove-product.png

Observation:
- Basket persistence is implemented using browser localStorage.
- The decrease button appeared disabled at quantity 1.
- Maximum stock validation and server-side price validation remain unverified.
- Checkout and payment were not tested.
- No application source code was modified during testing.

