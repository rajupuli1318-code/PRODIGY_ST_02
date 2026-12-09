# Bug Report – Compatibility Testing for an E-Commerce Website

## 1. Project Details

| Field | Details |
|---|---|
| Project Name | Compatibility Testing for an E-Commerce Website |
| Application | ShopLane E-Commerce Website |
| Application URL | https://shoplane-by-lassie.netlify.app/ |
| Testing Type | Cross-Browser and Cross-Device Compatibility Testing |
| Testing Method | Manual Testing |

## 2. Bug Details

### BUG_COMP_001: Search Does Not Respond to Enter Key

| Field | Details |
|---|---|
| Bug ID | BUG_COMP_001 |
| Feature | Search Functionality |
| Browsers | Chrome, Firefox, Edge |
| Steps | Enter a product name in the search bar and press Enter. |
| Actual Result | Matching suggestions appear, but pressing Enter produces no visible action. |
| Expected Result | Search should perform the intended action after pressing Enter. |
| Status | Needs Investigation |

### BUG_COMP_002: Search Bar Not Visible on Tablet and Mobile

| Field | Details |
|---|---|
| Bug ID | BUG_COMP_002 |
| Feature | Responsive Search Interface |
| Viewports | Tablet (768 × 1024), Mobile (375 × 667) |
| Actual Result | Search bar was not visible. |
| Expected Result | Search functionality should remain accessible as intended on smaller screens. |
| Status | Needs Investigation |

### BUG_COMP_003: Cart Icon Alignment Issue on Mobile

| Field | Details |
|---|---|
| Bug ID | BUG_COMP_003 |
| Feature | Responsive UI |
| Viewport | Mobile (375 × 667) |
| Actual Result | Cart icon was visible but not properly aligned. |
| Expected Result | Cart icon should be properly positioned. |
| Status | Needs Investigation |

### BUG_COMP_004: Hamburger Menu Not Visible on Mobile

| Field | Details |
|---|---|
| Bug ID | BUG_COMP_004 |
| Feature | Mobile Navigation |
| Viewport | Mobile (375 × 667) |
| Actual Result | Hamburger menu icon was not visible. |
| Expected Result | Mobile navigation should be accessible as intended. |
| Status | Needs Investigation |

### BUG_COMP_005: Footer Links Do Not Navigate

| Field | Details |
|---|---|
| Bug ID | BUG_COMP_005 |
| Feature | Footer Navigation |
| Links | About, Contact, and other footer links |
| Actual Result | Clicking the links only changed the text colour. No new page or section opened. |
| Expected Result | Intended navigation links should open their corresponding pages or sections. |
| Status | Needs Investigation |

### BUG_COMP_006: Cart Quantity Controls Not Visible

| Field | Details |
|---|---|
| Bug ID | BUG_COMP_006 |
| Feature | Shopping Cart |
| Actual Result | Quantity increase/decrease controls were not visible. |
| Expected Result | Quantity controls should be available if supported by the application requirements. |
| Status | Needs Investigation |

### BUG_COMP_007: Remove/Delete Option Not Visible

| Field | Details |
|---|---|
| Bug ID | BUG_COMP_007 |
| Feature | Shopping Cart |
| Actual Result | Remove/Delete option was not visible. |
| Expected Result | Remove option should be available if supported by the application requirements. |
| Status | Needs Investigation |

### BUG_COMP_008: Checkout Button Not Visible

| Field | Details |
|---|---|
| Bug ID | BUG_COMP_008 |
| Feature | Checkout |
| Actual Result | Checkout heading was visible, but no Checkout button was visible. |
| Expected Result | Checkout action should be available if supported by the application requirements. |
| Status | Needs Investigation |

### BUG_COMP_009: Continue Shopping Option Not Visible

| Field | Details |
|---|---|
| Bug ID | BUG_COMP_009 |
| Feature | Shopping Cart |
| Actual Result | Continue Shopping option was not visible. |
| Expected Result | Continue Shopping option should be available if supported by the application requirements. |
| Status | Needs Investigation |

## 3. Recommendations

1. Verify the expected search behaviour when pressing Enter.
2. Review the responsive search interface on tablet and mobile.
3. Improve mobile cart icon alignment.
4. Verify whether a mobile navigation menu is intended.
5. Check whether footer links have valid destinations.
6. Confirm the expected shopping cart controls and checkout options.
7. Retest all observations after any fixes.

## 4. Conclusion

Nine observations were recorded during compatibility testing. They require further investigation before being classified as confirmed defects. No confirmed compatibility defect has been established from these observations alone.
