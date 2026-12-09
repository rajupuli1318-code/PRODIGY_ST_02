# Testing Notes – Compatibility Testing for an E-Commerce Website

## 1. Project Information

- **Project Name:** Compatibility Testing for an E-Commerce Website
- **Application:** ShopLane E-Commerce Website
- **Application URL:** https://shoplane-by-lassie.netlify.app/
- **Testing Type:** Cross-Browser and Cross-Device Compatibility Testing
- **Testing Method:** Manual Testing

## 2. Testing Environment

### Browsers
- Google Chrome
- Mozilla Firefox
- Microsoft Edge
- Safari – Not Tested (Device Not Available)

### Device Viewports
- Desktop: 1366 × 768
- Tablet: 768 × 1024
- Mobile: 375 × 667

### Testing Tool
- Chrome DevTools – Device Toolbar

## 3. Positive Observations

1. Homepage loaded successfully in all three tested browsers.
2. Product images displayed correctly.
3. Product details matched the selected products.
4. Add to Cart functionality worked successfully.
5. Cart displayed the correct product information.
6. Cart total matched the selected product price.
7. Browser Back and Forward navigation worked successfully.
8. Product details page loaded successfully after refreshing.
9. Direct product URL access worked successfully.
10. External LinkedIn and website links opened successfully.

## 4. Observations Requiring Investigation

1. Search suggestions appeared, but pressing Enter produced no visible action.
2. Search bar was not visible on tablet and mobile.
3. Cart icon was not properly aligned on mobile.
4. Hamburger menu icon was not visible on mobile.
5. About, Contact, and other footer links did not navigate to another page or section.
6. Quantity increase/decrease controls were not visible in the cart.
7. Remove/Delete option was not visible.
8. Checkout heading appeared without a visible Checkout button.
9. Continue Shopping option was not visible.

## 5. Testing Limitations

- Safari compatibility testing was not performed because the required device was unavailable.
- Testing was performed manually using available browsers and responsive viewport emulation.
- Expected requirements for some cart controls and navigation elements were not available for confirmation.
- Observed behaviours requiring investigation have not been treated as confirmed defects.

## 6. Recommendations

- Verify search functionality across browsers.
- Review responsive design for tablet and mobile.
- Improve mobile navigation and cart icon alignment.
- Verify footer link destinations.
- Confirm expected shopping cart features.
- Perform regression testing after fixes.

## 7. Final Note

All observations were recorded based on actual manual testing. The purpose of this project is to evaluate the website's compatibility across different browsers and screen sizes and recommend improvements for a consistent user experience.
