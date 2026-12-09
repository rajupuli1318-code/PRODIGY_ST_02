# Test Cases – Compatibility Testing for an E-Commerce Website

## 1. Cross-Browser Compatibility Testing

| Test Case ID | Test Description | Expected Result |
|---|---|---|
| TC_COMP_001 | Open the website in Google Chrome. | Homepage should load successfully. |
| TC_COMP_002 | Open the website in Mozilla Firefox. | Homepage should load successfully. |
| TC_COMP_003 | Open the website in Microsoft Edge. | Homepage should load successfully. |
| TC_COMP_004 | Verify product images across browsers. | Product images should display correctly. |
| TC_COMP_005 | Verify homepage layout across browsers. | Page elements should be properly aligned. |
| TC_COMP_006 | Click a product image. | Correct product details page should open. |
| TC_COMP_007 | Click Add to Cart. | Selected product should be added to the cart. |
| TC_COMP_008 | Open the shopping cart. | Selected product details should be displayed correctly. |
| TC_COMP_009 | Verify the cart total amount. | Cart total should match the selected product price. |
| TC_COMP_010 | Enter a product name in the search bar and press Enter. | Search should respond appropriately to the entered query. |

## 2. Cross-Device Compatibility Testing

| Test Case ID | Test Description | Expected Result |
|---|---|---|
| TC_COMP_011 | Open the website at 1366 × 768 resolution. | Desktop layout should display correctly. |
| TC_COMP_012 | Open the website at 768 × 1024 resolution. | Tablet layout should display correctly. |
| TC_COMP_013 | Open the website at 375 × 667 resolution. | Mobile layout should display correctly. |
| TC_COMP_014 | Verify product images on different screen sizes. | Images should display without distortion. |
| TC_COMP_015 | Verify search bar visibility on desktop. | Search bar should be visible and aligned. |
| TC_COMP_016 | Verify search bar visibility on tablet and mobile. | Search interface should be accessible as intended. |
| TC_COMP_017 | Verify cart icon alignment on desktop and tablet. | Cart icon should be visible and properly aligned. |
| TC_COMP_018 | Verify cart icon alignment on mobile. | Cart icon should be properly positioned. |
| TC_COMP_019 | Open a product details page on tablet and mobile. | Product details should display correctly. |
| TC_COMP_020 | Verify Add to Cart on tablet and mobile. | Product should be added successfully. |

## 3. Navigation and Link Testing

| Test Case ID | Test Description | Expected Result |
|---|---|---|
| TC_COMP_021 | Click a product image from the homepage. | Corresponding product details page should open. |
| TC_COMP_022 | Click the browser Back button. | User should return to the homepage. |
| TC_COMP_023 | Click the browser Forward button. | Product details page should open again. |
| TC_COMP_024 | Refresh the product details page. | Page should reload successfully. |
| TC_COMP_025 | Open a product details URL directly in a new tab. | Correct product details page should load. |
| TC_COMP_026 | Click the About footer link. | Intended About page or section should open. |
| TC_COMP_027 | Click the Contact footer link. | Intended Contact page or section should open. |
| TC_COMP_028 | Click the LinkedIn external link. | LinkedIn page should open successfully. |
| TC_COMP_029 | Click the external website link. | External website should open successfully. |

## 4. Shopping Cart Testing

| Test Case ID | Test Description | Expected Result |
|---|---|---|
| TC_COMP_030 | Add a product to the cart. | Cart count should increase. |
| TC_COMP_031 | Open the cart after adding a product. | Selected product should be displayed. |
| TC_COMP_032 | Verify product name, image, and price in the cart. | Product information should match the selected item. |
| TC_COMP_033 | Verify cart total amount. | Total should match the product price. |
| TC_COMP_034 | Check quantity controls in the cart. | Quantity controls should be available if supported. |
| TC_COMP_035 | Check Remove/Delete option in the cart. | Remove option should be available if supported. |
| TC_COMP_036 | Check Checkout button in the cart. | Checkout action should be available if supported. |
| TC_COMP_037 | Check Continue Shopping option. | Continue Shopping option should be available if supported. |

## 5. Search Functionality Testing

| Test Case ID | Test Description | Expected Result |
|---|---|---|
| TC_COMP_038 | Enter a product name in the search bar. | Matching product suggestions should appear. |
| TC_COMP_039 | Press Enter after entering a product name. | Search should perform the expected action. |
| TC_COMP_040 | Check search bar visibility on mobile and tablet. | Search should remain accessible as intended. |

## Testing Notes
- Safari was not tested because the required device was unavailable.
- Test cases are based on manual observations.
- Items marked as conditional require confirmation of the website's intended functionality before being treated as defects.
