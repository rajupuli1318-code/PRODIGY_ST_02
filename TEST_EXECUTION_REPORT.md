# Test Execution Report – Compatibility Testing for an E-Commerce Website

## 1. Project Details

| Field | Details |
|---|---|
| Project Name | Compatibility Testing for an E-Commerce Website |
| Application | ShopLane E-Commerce Website |
| Application URL | https://shoplane-by-lassie.netlify.app/ |
| Testing Type | Cross-Browser and Cross-Device Compatibility Testing |
| Testing Method | Manual Testing |

## 2. Browser Testing Results

| Browser | Test Area | Actual Result | Status |
|---|---|---|---|
| Google Chrome | Homepage and layout | Homepage loaded and layout displayed correctly. | PASS |
| Google Chrome | Product images | Product images displayed correctly. | PASS |
| Google Chrome | Product details | Correct product details were displayed. | PASS |
| Google Chrome | Add to Cart | Product was added successfully. | PASS |
| Google Chrome | Cart details and total | Product information and total amount matched. | PASS |
| Google Chrome | Search | Suggestions appeared, but pressing Enter produced no visible action. | NEEDS INVESTIGATION |
| Mozilla Firefox | Homepage and layout | Homepage loaded and layout displayed correctly. | PASS |
| Mozilla Firefox | Product images | Product images displayed correctly. | PASS |
| Mozilla Firefox | Product details | Correct product details were displayed. | PASS |
| Mozilla Firefox | Add to Cart | Product was added successfully. | PASS |
| Mozilla Firefox | Cart details and total | Product information and total amount matched. | PASS |
| Mozilla Firefox | Search | Suggestions appeared, but pressing Enter produced no visible action. | NEEDS INVESTIGATION |
| Microsoft Edge | Homepage and layout | Homepage loaded and layout displayed correctly. | PASS |
| Microsoft Edge | Product images | Product images displayed correctly. | PASS |
| Microsoft Edge | Product details | Correct product details were displayed. | PASS |
| Microsoft Edge | Add to Cart | Product was added successfully. | PASS |
| Microsoft Edge | Cart details and total | Product information and total amount matched. | PASS |
| Microsoft Edge | Search | Suggestions appeared, but pressing Enter produced no visible action. | NEEDS INVESTIGATION |
| Safari | Browser compatibility | Testing was not performed because the required device was unavailable. | NOT TESTED |

## 3. Responsive Testing Results

| Device | Viewport | Test Area | Actual Result | Status |
|---|---|---|---|---|
| Desktop | 1366 × 768 | Homepage layout | Layout displayed correctly without overlapping or cut-off content. | PASS |
| Desktop | 1366 × 768 | Product images | Images displayed correctly. | PASS |
| Desktop | 1366 × 768 | Search bar | Search bar was visible and aligned. | PASS |
| Desktop | 1366 × 768 | Cart icon | Cart icon was visible and aligned. | PASS |
| Desktop | 1366 × 768 | Product and cart details | Product details and cart total were correct. | PASS |
| Tablet | 768 × 1024 | Homepage layout | Layout displayed correctly without overlapping or cut-off content. | PASS |
| Tablet | 768 × 1024 | Product images | Images displayed correctly. | PASS |
| Tablet | 768 × 1024 | Search bar | Search bar was not visible. | NEEDS INVESTIGATION |
| Tablet | 768 × 1024 | Cart icon | Cart icon was visible and aligned. | PASS |
| Tablet | 768 × 1024 | Product and cart details | Product details and cart total were correct. | PASS |
| Mobile | 375 × 667 | Homepage layout | Layout displayed without overlapping or cut-off content. | PASS |
| Mobile | 375 × 667 | Product images | Images displayed correctly. | PASS |
| Mobile | 375 × 667 | Search bar | Search bar was not visible. | NEEDS INVESTIGATION |
| Mobile | 375 × 667 | Cart icon | Cart icon was visible but not properly aligned. | NEEDS INVESTIGATION |
| Mobile | 375 × 667 | Product and cart details | Product details and cart total were correct. | PASS |
| Mobile | 375 × 667 | Hamburger menu | Menu icon was not visible. | NEEDS INVESTIGATION |

## 4. Navigation and Footer Link Results

| Test Area | Actual Result | Status |
|---|---|---|
| Product image navigation | Product details page opened successfully. | PASS |
| Browser Back button | Returned to the homepage successfully. | PASS |
| Browser Forward button | Opened the product details page successfully. | PASS |
| Refresh product details page | Page loaded successfully after refreshing. | PASS |
| Direct product URL | Product details page opened successfully in a new tab. | PASS |
| About footer link | No new page or section opened; only text colour changed. | NEEDS INVESTIGATION |
| Contact footer link | No new page or section opened; only text colour changed. | NEEDS INVESTIGATION |
| Other footer links | Similar behaviour was observed. | NEEDS INVESTIGATION |
| LinkedIn external link | LinkedIn page opened successfully. | PASS |
| External website link | Website opened successfully in a new tab. | PASS |

## 5. Shopping Cart Observations

| Feature | Actual Result | Status |
|---|---|---|
| Product display | Selected product was displayed correctly. | PASS |
| Product information | Name, image, and price matched. | PASS |
| Cart total | Total amount matched the product price. | PASS |
| Quantity controls | Not visible. | NEEDS INVESTIGATION |
| Remove/Delete option | Not visible. | NEEDS INVESTIGATION |
| Checkout button | Checkout heading was visible, but no button was visible. | NEEDS INVESTIGATION |
| Continue Shopping option | Not visible. | NEEDS INVESTIGATION |

## 6. Overall Test Summary

- Browsers tested: Chrome, Firefox, and Edge.
- Safari: Not tested.
- Responsive viewports tested: Desktop, Tablet, and Mobile.
- Product navigation and Add to Cart functionality worked successfully.
- Product details and cart totals matched the selected products.
- Some search, responsive layout, footer link, and cart interface behaviours require further investigation.

## 7. Conclusion

The ShopLane e-commerce website was tested across three browsers and three screen sizes. Core product navigation and shopping cart operations worked successfully. Some UI and functionality observations require further investigation to confirm whether they are compatibility defects or intended website behaviour.

## 8. Note
Statuses marked NEEDS INVESTIGATION are observations and should not be treated as confirmed defects without verifying the expected requirements.
