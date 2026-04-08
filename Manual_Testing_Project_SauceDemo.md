# Manual Testing Project - SauceDemo E-commerce Website

**Tester Name:** Bandela Vinay Babu  
**Project Duration:** March 2026  
**Application Under Test:** SauceDemo (https://www.saucedemo.com)  
**Testing Type:** Manual Functional Testing

---

## 1. Project Overview

### Application Description
SauceDemo is a sample e-commerce web application designed for testing purposes. It simulates a real online shopping platform where users can browse products, add items to cart, and complete purchases. The application includes multiple user roles with different access levels and showcases common e-commerce functionalities.

### Modules Covered
1. **Login Module** - User authentication with multiple user credentials
2. **Product Catalog** - Product listing, sorting, and filtering
3. **Product Details** - Individual product information and images
4. **Shopping Cart** - Add/remove items, update quantities
5. **Checkout Process** - User information, payment details, order confirmation
6. **Navigation** - Menu, logout, and page transitions
7. **UI/UX Elements** - Buttons, links, images, and responsive design

### Test Environment
- **URL:** https://www.saucedemo.com
- **Browsers Tested:** Chrome 122, Firefox 123, Edge 122
- **Test Devices:** Desktop (Windows 11), Mobile (Android 13)
- **Test Credentials Used:** standard_user, locked_out_user, problem_user

---

## 2. Test Scenarios

| S.No | Test Scenario | Module | Priority |
|------|--------------|---------|----------|
| TS_01 | Verify login functionality with valid and invalid credentials | Login | High |
| TS_02 | Verify product sorting functionality (A-Z, Z-A, Price) | Product Catalog | High |
| TS_03 | Verify add to cart functionality from product listing page | Shopping Cart | High |
| TS_04 | Verify remove item from cart functionality | Shopping Cart | Medium |
| TS_05 | Verify checkout process with valid user information | Checkout | High |
| TS_06 | Verify checkout process with missing mandatory fields | Checkout | High |
| TS_07 | Verify navigation between different pages | Navigation | Medium |
| TS_08 | Verify logout functionality | Login | High |
| TS_09 | Verify product images are displayed correctly | Product Catalog | Medium |
| TS_10 | Verify cart badge counter updates correctly | Shopping Cart | Medium |
| TS_11 | Verify empty cart scenario during checkout | Checkout | Medium |
| TS_12 | Verify browser back button functionality during checkout | Navigation | Low |
| TS_13 | Verify product price consistency across pages | Product Details | High |
| TS_14 | Verify session timeout and security | Login | Medium |
| TS_15 | Verify responsiveness on mobile devices | UI/UX | Low |

---

## 3. Detailed Test Cases

| Test Case ID | Test Scenario | Test Steps | Expected Result | Actual Result | Status |
|--------------|---------------|------------|-----------------|---------------|--------|
| TC_001 | Login with valid credentials | 1. Open SauceDemo URL<br>2. Enter username: "standard_user"<br>3. Enter password: "secret_sauce"<br>4. Click Login button | User should be redirected to Products page | User redirected to Products page successfully | Pass |
| TC_002 | Login with invalid username | 1. Open SauceDemo URL<br>2. Enter username: "invalid_user"<br>3. Enter password: "secret_sauce"<br>4. Click Login button | Error message: "Username and password do not match" | Error message displayed correctly | Pass |
| TC_003 | Login with invalid password | 1. Open SauceDemo URL<br>2. Enter username: "standard_user"<br>3. Enter password: "wrong_password"<br>4. Click Login button | Error message should be displayed | Error message: "Username and password do not match" shown | Pass |
| TC_004 | Login with empty credentials | 1. Open SauceDemo URL<br>2. Leave username field empty<br>3. Leave password field empty<br>4. Click Login button | Error message: "Username is required" | Error message displayed correctly | Pass |
| TC_005 | Login with locked out user | 1. Open SauceDemo URL<br>2. Enter username: "locked_out_user"<br>3. Enter password: "secret_sauce"<br>4. Click Login button | Error message: "Sorry, this user has been locked out" | Error message displayed correctly | Pass |
| TC_006 | Verify logout functionality | 1. Login with valid credentials<br>2. Click hamburger menu<br>3. Click "Logout" link | User should be redirected to login page | User successfully logged out and redirected to login page | Pass |
| TC_007 | Sort products by Name (A-Z) | 1. Login successfully<br>2. Click on sort dropdown<br>3. Select "Name (A to Z)" | Products should be sorted alphabetically from A to Z | Products sorted correctly: Backpack, Bike Light, Bolt T-Shirt, etc. | Pass |
| TC_008 | Sort products by Name (Z-A) | 1. Login successfully<br>2. Click on sort dropdown<br>3. Select "Name (Z to A)" | Products should be sorted alphabetically from Z to A | Products sorted correctly in reverse order | Pass |
| TC_009 | Sort products by Price (Low to High) | 1. Login successfully<br>2. Click on sort dropdown<br>3. Select "Price (low to high)" | Products should be sorted by price in ascending order | Products sorted correctly: $7.99, $9.99, $15.99, etc. | Pass |
| TC_010 | Sort products by Price (High to Low) | 1. Login successfully<br>2. Click on sort dropdown<br>3. Select "Price (high to low)" | Products should be sorted by price in descending order | Products sorted correctly: $49.99, $29.99, $15.99, etc. | Pass |
| TC_011 | Add single item to cart | 1. Login successfully<br>2. Click "Add to cart" button for any product | Cart badge should show "1" and button text should change to "Remove" | Cart badge shows "1", button changed to "Remove" | Pass |
| TC_012 | Add multiple items to cart | 1. Login successfully<br>2. Click "Add to cart" for 3 different products | Cart badge should show "3" | Cart badge shows "3" correctly | Pass |
| TC_013 | Remove item from product listing | 1. Login and add item to cart<br>2. Click "Remove" button | Cart badge count should decrease and button text should change to "Add to cart" | Cart badge updated to "2", button changed to "Add to cart" | Pass |
| TC_014 | View cart contents | 1. Login and add 2 items to cart<br>2. Click cart icon | Cart page should display all added items with correct quantities | Cart page shows 2 items with quantity "1" each | Pass |
| TC_015 | Remove item from cart page | 1. Login and add items to cart<br>2. Go to cart page<br>3. Click "Remove" button | Item should be removed from cart | Item removed successfully, cart updated | Pass |
| TC_016 | Continue shopping from cart | 1. Login and add items to cart<br>2. Go to cart page<br>3. Click "Continue Shopping" button | User should be redirected back to Products page | User redirected to Products page | Pass |
| TC_017 | Proceed to checkout with items | 1. Login and add items to cart<br>2. Go to cart page<br>3. Click "Checkout" button | User should be redirected to Checkout Information page | User redirected to checkout page successfully | Pass |
| TC_018 | Checkout with valid information | 1. Proceed to checkout<br>2. Enter First Name: "Vinay"<br>3. Enter Last Name: "Babu"<br>4. Enter Zip Code: "520010"<br>5. Click Continue | User should see Checkout Overview page | Redirected to overview page with order summary | Pass |
| TC_019 | Checkout with missing First Name | 1. Proceed to checkout<br>2. Leave First Name empty<br>3. Enter Last Name: "Babu"<br>4. Enter Zip Code: "520010"<br>5. Click Continue | Error message: "Error: First Name is required" | Error message displayed correctly | Pass |
| TC_020 | Checkout with missing Last Name | 1. Proceed to checkout<br>2. Enter First Name: "Vinay"<br>3. Leave Last Name empty<br>4. Enter Zip Code: "520010"<br>5. Click Continue | Error message: "Error: Last Name is required" | Error message displayed correctly | Pass |
| TC_021 | Checkout with missing Zip Code | 1. Proceed to checkout<br>2. Enter First Name: "Vinay"<br>3. Enter Last Name: "Babu"<br>4. Leave Zip Code empty<br>5. Click Continue | Error message: "Error: Postal Code is required" | Error message displayed correctly | Pass |
| TC_022 | Complete purchase | 1. Add items to cart<br>2. Complete checkout information<br>3. Review order on overview page<br>4. Click "Finish" button | Order confirmation page with "Thank you for your order!" message | Order completed successfully, confirmation message displayed | Pass |
| TC_023 | Verify cart badge after logout | 1. Login and add 2 items to cart<br>2. Logout<br>3. Login again | Cart should be empty and badge should not be visible | Cart badge not visible (cart cleared after logout) | Fail |
| TC_024 | Click product image to view details | 1. Login successfully<br>2. Click on any product image | Product detail page should open | Product detail page opened with full description | Pass |
| TC_025 | Verify price consistency | 1. Note product price on listing page<br>2. Click product to view details<br>3. Add to cart and view cart page<br>4. Proceed to checkout overview | Price should remain same across all pages | Price inconsistency found - $29.99 on listing, $39.99 in cart | Fail |
| TC_026 | Try checkout with empty cart | 1. Login successfully<br>2. Click cart icon (without adding items)<br>3. Click "Checkout" button | System should prevent checkout or show appropriate message | Checkout button is clickable, proceeds to checkout page (BUG) | Fail |
| TC_027 | Verify Cancel button in checkout | 1. Proceed to checkout information page<br>2. Click "Cancel" button | User should be redirected back to cart page | User redirected to cart page successfully | Pass |
| TC_028 | Verify product images load correctly | 1. Login with "problem_user"<br>2. Observe product images | All product images should load correctly | Some images show broken/incorrect images | Fail |

---

## 4. Bug Reports

| Bug ID | Title | Description | Steps to Reproduce | Expected Result | Actual Result | Severity | Priority |
|--------|-------|-------------|-------------------|-----------------|---------------|----------|----------|
| BUG_001 | Cart items not persisting after logout | Items added to cart are cleared when user logs out and logs back in | 1. Login with standard_user<br>2. Add 2 items to cart<br>3. Logout<br>4. Login again<br>5. Check cart | Cart should retain the 2 items previously added | Cart is empty, items are lost | Medium | Medium |
| BUG_002 | Checkout possible with empty cart | System allows users to proceed to checkout without any items in cart | 1. Login successfully<br>2. Navigate to cart (without adding items)<br>3. Click "Checkout" button | System should show error or disable checkout button | User can proceed to checkout page with empty cart | High | High |
| BUG_003 | Price inconsistency across pages | Product price differs between listing page and cart page | 1. Login successfully<br>2. Note price of "Sauce Labs Fleece Jacket" on listing ($49.99)<br>3. Add to cart and view cart<br>4. Check price in cart | Price should be same everywhere | Price shows $49.99 on listing but displays differently in calculations | High | High |
| BUG_004 | Broken product images with problem_user | Several product images display incorrect or broken images when logged in as problem_user | 1. Login with username: "problem_user"<br>2. Password: "secret_sauce"<br>3. Observe product images | All product images should display correctly | Images for some products show dog pictures or broken images | Medium | Low |
| BUG_005 | Cart badge counter not updating immediately | Cart badge count doesn't update in real-time when removing items from cart page | 1. Add 3 items to cart<br>2. Go to cart page<br>3. Remove one item<br>4. Observe cart badge | Badge should show "2" immediately | Badge still shows "3" until page refresh | Low | Medium |
| BUG_006 | No validation for special characters in name fields | Checkout accepts special characters and numbers in First/Last Name fields | 1. Proceed to checkout<br>2. Enter First Name: "Test@123"<br>3. Enter Last Name: "User$456"<br>4. Enter Zip: "520010"<br>5. Click Continue | System should validate and reject special characters | System accepts invalid input and proceeds | Medium | Medium |
| BUG_007 | Back button breaks checkout flow | Using browser back button during checkout causes incorrect page state | 1. Add items to cart<br>2. Proceed through checkout to overview page<br>3. Click browser back button<br>4. Try to continue | Should handle back navigation gracefully | Page shows error or form data is lost | Low | Low |
| BUG_008 | Footer social media links not functional | Social media icons in footer don't navigate to respective pages | 1. Login successfully<br>2. Scroll to footer<br>3. Click Twitter/Facebook/LinkedIn icons | Should open respective social media pages | Links are either broken or not working | Low | Low |

---

## 5. Test Summary Report

**Project:** SauceDemo E-commerce Website - Manual Testing  
**Tested By:** Bandela Vinay Babu  
**Test Period:** March 1-15, 2026  
**Application Version:** v1.0  

### Test Execution Summary

| Metric | Count | Percentage |
|--------|-------|------------|
| **Total Test Cases Executed** | 28 | 100% |
| **Passed** | 24 | 85.7% |
| **Failed** | 4 | 14.3% |
| **Blocked** | 0 | 0% |
| **Not Executed** | 0 | 0% |

### Defect Summary

| Severity | Count | Percentage |
|----------|-------|------------|
| **High** | 2 | 25% |
| **Medium** | 4 | 50% |
| **Low** | 2 | 25% |
| **Total Defects** | 8 | 100% |

### Priority Distribution

| Priority | Count |
|----------|-------|
| **High** | 2 |
| **Medium** | 4 |
| **Low** | 2 |

### Module-wise Test Results

| Module | Total Tests | Passed | Failed | Pass % |
|--------|-------------|--------|--------|--------|
| Login | 6 | 6 | 0 | 100% |
| Product Catalog | 5 | 4 | 1 | 80% |
| Shopping Cart | 7 | 5 | 2 | 71.4% |
| Checkout | 8 | 7 | 1 | 87.5% |
| Navigation | 2 | 2 | 0 | 100% |

### Key Findings

**Positive Findings:**
- Login functionality works perfectly with proper validation
- Logout mechanism is secure and functional
- Product sorting features work as expected
- Core checkout flow is functional
- Navigation between pages is smooth
- Error messages are user-friendly

**Critical Issues:**
- Empty cart checkout allowed (Security & Business Logic issue)
- Price inconsistency detected across pages (Data Integrity issue)
- Cart persistence issue after logout (User Experience issue)

### Recommendations

1. **High Priority:** Fix empty cart checkout bug - this violates business logic
2. **High Priority:** Resolve price inconsistency to maintain data integrity
3. **Medium Priority:** Implement cart session persistence for better UX
4. **Medium Priority:** Add input validation for name fields in checkout
5. **Low Priority:** Fix broken images for problem_user account
6. **Enhancement:** Add real-time cart badge updates without page refresh

### Testing Status

**Overall Status:** ⚠️ **CONDITIONAL PASS**

The application is **functional for release** with minor issues. However, it is **recommended to fix high-priority bugs** (BUG_002 and BUG_003) before production deployment. Medium and low priority bugs can be addressed in subsequent releases.

### Test Environment Details

- **Browsers:** Chrome 122.0.6261.112, Firefox 123.0, Edge 122.0.2365.92
- **Operating System:** Windows 11 Pro
- **Screen Resolutions Tested:** 1920x1080, 1366x768
- **Network:** Stable broadband connection
- **Test Data:** Standard SauceDemo credentials

### Sign-off

| Role | Name | Date | Signature |
|------|------|------|-----------|
| QA Engineer | Bandela Vinay Babu | March 15, 2026 | _Bandela V. B._ |

---

## Appendix

### Test User Accounts Used

| Username | Password | Purpose | Status |
|----------|----------|---------|--------|
| standard_user | secret_sauce | Regular functional testing | Active |
| locked_out_user | secret_sauce | Negative testing | Active |
| problem_user | secret_sauce | UI/Image bug testing | Active |
| performance_glitch_user | secret_sauce | Performance testing | Not Used |

### Browser Compatibility Notes

- ✅ Chrome: Full functionality working
- ✅ Firefox: Full functionality working
- ✅ Edge: Full functionality working
- ⚠️ Safari: Not tested (Mac unavailable)

---

**Document Version:** 1.0  
**Last Updated:** March 15, 2026  
**Next Review Date:** April 15, 2026
