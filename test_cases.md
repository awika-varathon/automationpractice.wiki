## Test Case: About
From website's function, creating test case in 3 groups. 
* Test Case: Add
* Test Case: Delete
* Test Case: Edit

## Test Case: Add
### Add: Website can add product from 
* Product card: Click button 'Add To Cart'
* View detail page: 'Product card' clcik button 'More' then view detail page click button 'Add To Cart'
* Quickview popup: 'Product card' clcik button 'Quickview' then quickview popup click button 'Add To Cart'

| Name  | Test Case Type | Test Step  |  Detail  |  Expected Result  | 
| ------------- |:-------------:|:-------------:|:-------------:|:-------------:|
| e2e_a01      | Test Function (Positive)    | [Test Step: Wiki](https://github.com/awika-varathon/automationpractice/wiki/test_cases-e2e_a01)     |**Order:** <br>- Buy '1 full-priced product' add product from ‘product card’ <br> **Payment method:** 'bank wire'  <br> **Delivery address:** 'My Address' <br> **Billing addres:** 'My Address'    | Buy 1 full-priced products of the correct size, color, and qty successfully with the order number.    |
| e2e_a02      | Test Function (Positive)    | [Test Step: Wiki](https://github.com/awika-varathon/automationpractice/wiki/test_cases-e2e_a02)     | **Order:** <br>- Buy '3 full-priced product' add product from view detail page<br> **Payment method:** 'bank wire'  <br> **Delivery address:** 'My Address' <br> **Billing addres:** 'My Address'  | Buy 3 full-priced products of the correct size, color, and qty successfully with the order number.  |
| e2e_a03      | Test Function (Positive)    | [Test Step: Wiki](https://github.com/awika-varathon/automationpractice/wiki/test_cases-e2e_a03)     |**Order:** <br>- Buy '3 full-priced product' add product from quickview detail page<br> **Payment method:** 'bank wire'  <br> **Delivery address:** 'My Address' <br> **Billing addres:** 'My Address'  | Buy 3 full-priced products of the correct size, color, and qty successfully with the order number.   |
| e2e_a04      | Test Function (Positive)    | [Test Step: Wiki](https://github.com/awika-varathon/automationpractice/wiki/test_cases-e2e_a04)     | **Order:** <br>- Buy '1 full-priced product' add product from ‘product card’ <br>- Buy '2 full-priced product' add product from view detail page <br> **Payment method:** 'check'  <br> **Delivery address:** 'My Address' <br> **Billing addres:** 'My Address'  |Buy 3 full-priced products of the correct size, color, and qty successfully with the order number.  |
| e2e_a05      | Test Function (Positive)    | [Test Step: Wiki](https://github.com/awika-varathon/automationpractice/wiki/test_cases-e2e_a05)     |  **Order:** <br>- Buy '1 discount-priced product' add product from ‘product card’ <br> **Payment method:** 'bank wire'  <br> **Delivery address:** 'My Address' <br> **Billing addres:** 'Invoice Address' | Buy 1 discount-priced products of the correct size, color, and qty successfully with the order number.   |
| e2e_a06      | Test Function (Positive)    | [Test Step: Wiki](https://github.com/awika-varathon/automationpractice/wiki/test_cases-e2e_a06)     |  **Order:** <br>- Buy '4 discount-priced product' add product from view detail page<br> **Payment method:** 'bank wire'  <br> **Delivery address:** 'My Address' <br> **Billing addres:** 'My Address' | Buy 4 discount-priced products of the correct size, color, and qty successfully with the order number.  |
| e2e_a07      | Test Function (Positive)    | [Test Step: Wiki](https://github.com/awika-varathon/automationpractice/wiki/test_cases-e2e_a07)     |  **Order:** <br>- Buy '1 full-priced product' add product from ‘product card’ <br>- Buy '2 full-priced product' add product from view detail page <br> - Buy '3 discount-priced product' add product from quickview detail page <br>**Payment method:** 'check'  <br> **Delivery address:** 'Invoice Address' <br> **Billing addres:** 'My Address'   | Buy 6 full-priced products of the correct size, color, and qty successfully with the order number.   |

## Test Case: Delete
### Add: Website can delete product from 
* Cart: Click button ‘x’ of prodect
* Shopping Cart Summary: Click button ‘trash’ of prodect

| Name  | Test Case Type | Test Step  |  Detail  |  Expected Result  | 
| ------------- |:-------------:|:-------------:|:-------------:|:-------------:|
| e2e_d01      | Test Function (Positive)    | [Test Step: Wiki](https://github.com/awika-varathon/automationpractice/wiki/test_cases-e2e_d01)     | **Order:** <br>- Buy '1 full-priced product' add product from ‘product card’ then delete product from ‘Cart’ <br>  | 'Cart' and 'Shopping Cart Summary' show no product selected.  |
| e2e_d02      | Test Function (Positive)    | [Test Step: Wiki](https://github.com/awika-varathon/automationpractice/wiki/test_cases-e2e_d02)     | **Order:** <br>- Buy '1 full-priced product' add product from ‘product card’ then delete product from 'Shopping Cart Summary' <br> |  'Cart' and 'Shopping Cart Summary' show no product selected. |
| e2e_d03      | Test Function (Positive)    | [Test Step: Wiki](https://github.com/awika-varathon/automationpractice/wiki/test_cases-e2e_d03)     | **Order:** <br>- Buy '1 full-priced product' add product from ‘product card’ <br>- Buy '2 full-priced product' add product from view detail page <br>- Delete 1st product from 'Shopping Cart Summary'<br> **Payment method:** 'bank wire'  <br> **Delivery address:** 'My Address' <br> **Billing addres:** 'My Address'  |  Buy 2 full-priced products of the correct size, color, and qty successfully with the order number.  |
| e2e_d04      | Test Function (Positive)    | [Test Step: Wiki](https://github.com/awika-varathon/automationpractice/wiki/test_cases-e2e_d04)     | **Order:** <br>- Buy '1 full-priced product' add product from ‘product card’ <br>- Buy '2 full-priced product' add product from view detail page <br>- Delete 1st product from 'Cart'<br> **Payment method:** 'bank wire'  <br> **Delivery address:** 'My Address' <br> **Billing addres:** 'My Address'  | Buy 2 full-priced products of the correct size, color, and qty successfully with the order number.   |

## Test Case: Edit
### Add: Website can edit product from 
* Shopping Cart Summary: Edit prodect' qty by input or click icon

| Name  | Test Case Type | Test Step  |  Detail  |  Expected Result  | 
| ------------- |:-------------:|:-------------:|:-------------:|:-------------:|
| e2e_e01      | Test Function (Positive)    | [Test Step: Wiki](https://github.com/awika-varathon/automationpractice/wiki/test_cases-e2e_e01)     | **Order:** <br>- Buy '1 full-priced product' add product from ‘product card’ <br> - Edit product’s qty<br> **Payment method:** 'bank wire'  <br> **Delivery address:** 'My Address' <br> **Billing addres:** 'My Address'   | Buy 3 full-priced products of the correct size, color, and qty successfully with the order number.   |
| e2e_e02      | Test Function (Positive)    | [Test Step: Wiki](https://github.com/awika-varathon/automationpractice/wiki/test_cases-e2e_e02)     | **Order:** <br>- Buy '1 full-priced product' add product from ‘product card’ <br>- Buy '3 full-priced product' add product from view detail page <br>- Edit 2nd product’s qty<br> **Payment method:** 'bank wire'  <br> **Delivery address:** 'My Address' <br> **Billing addres:** 'My Address'   |  Buy 2 full-priced products of the correct size, color, and qty successfully with the order number.  |