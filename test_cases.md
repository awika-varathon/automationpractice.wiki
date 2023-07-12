## Test Cases: About
From website's function, creating e2e test cases in 3 groups. 
* Test Cases: Add
* Test Cases: Delete
* Test Cases: Edit

**All Test Cases Test Steps Video:** [Video Playlist (Youtube)](https://www.youtube.com/playlist?list=PLftzT3wjXoLJOQqczylg_x0dldF6RLfkK) 

## Test Cases: Add
### Add: Website can add product from 
<details>
<summary><b>Product card: </b>Clicking button 'Add To Cart'</summary>
<img src="" alt="add-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/25e343bb-11f2-4e10-beb9-02e670468340" alt="add-01-01" width="1000"/>
</details>

<details>
<summary><b>View detail page: </b>'Product card', clicking button 'More' then view detail page clicks button 'Add To Cart'</summary>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/99f0b5ee-6ee8-4831-bb0e-71938bfe8abb" alt="add-02-01" width="800"/>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/ee42a399-fd19-4c81-b78d-32de0a05de8b" alt="add-02-02" width="800"/>
</details>

<details>
<summary><b>Quickview popup: </b>'Product card', clicking button 'Quickview' then quickview popup clicks button 'Add To Cart'</summary>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/47cdb263-0185-46fd-a68a-d906a155fd3b" alt="add-03-01" width="800"/>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/b7e89ef2-8ff4-4506-b1d7-fd0d9ff8b1ab" alt="add-03-02" width="800"/>
</details>

| Name  | Test Case Type | Test Step  |  Detail  |  Expected Result  | 
| ------------- |:-------------:|:-------------:|:-------------:|:-------------:|
| e2e_a01      | Test Function (Positive)    | [Test Step: Wiki](https://github.com/awika-varathon/automationpractice/wiki/test_cases-e2e_a01)<br> [Test Step: Video (Youtube)](https://youtu.be/gB_gHhtxVrw)     |**Order:** <br>- Buy '1 full-priced product' add product from ‘product card’ <br> **Payment method:** 'bank wire'  <br> **Delivery address:** 'My Address' <br> **Billing addres:** 'My Address'    | Buy 1 full-priced products of the correct size, color, and qty successfully with the order number.    |
| e2e_a02      | Test Function (Positive)    | [Test Step: Wiki](https://github.com/awika-varathon/automationpractice/wiki/test_cases-e2e_a02) <br> [Test Step: Video (Youtube)](https://youtu.be/YG05CgNM0i0)     | **Order:** <br>- Buy '3 full-priced product' add product from view detail page<br> **Payment method:** 'bank wire'  <br> **Delivery address:** 'My Address' <br> **Billing addres:** 'My Address'  | Buy 3 full-priced products of the correct size, color, and qty successfully with the order number.  |
| e2e_a03      | Test Function (Positive)    | [Test Step: Wiki](https://github.com/awika-varathon/automationpractice/wiki/test_cases-e2e_a03) <br> [Test Step: Video (Youtube)](https://youtu.be/5N1XUJcDBqc)     |**Order:** <br>- Buy '3 full-priced product' add product from quickview detail page<br> **Payment method:** 'bank wire'  <br> **Delivery address:** 'My Address' <br> **Billing addres:** 'My Address'  | Buy 3 full-priced products of the correct size, color, and qty successfully with the order number.   |
| e2e_a04      | Test Function (Positive)    | [Test Step: Wiki](https://github.com/awika-varathon/automationpractice/wiki/test_cases-e2e_a04) <br> [Test Step: Video (Youtube)](https://youtu.be/cNJ_0KdyUWY)     | **Order:** <br>- Buy '1 full-priced product' add product from ‘product card’ <br>- Buy '2 full-priced product' add product from view detail page <br> **Payment method:** 'check'  <br> **Delivery address:** 'My Address' <br> **Billing addres:** 'My Address'  |Buy 3 full-priced products of the correct size, color, and qty successfully with the order number.  |
| e2e_a05      | Test Function (Positive)    | [Test Step: Wiki](https://github.com/awika-varathon/automationpractice/wiki/test_cases-e2e_a05) <br> [Test Step: Video (Youtube)](https://youtu.be/5wzGNg1JhsA)     |  **Order:** <br>- Buy '1 discount-priced product' add product from ‘product card’ <br> **Payment method:** 'bank wire'  <br> **Delivery address:** 'My Address' <br> **Billing addres:** 'Invoice Address' | Buy 1 discount-priced products of the correct size, color, and qty successfully with the order number.   |
| e2e_a06      | Test Function (Positive)    | [Test Step: Wiki](https://github.com/awika-varathon/automationpractice/wiki/test_cases-e2e_a06) <br> [Test Step: Video (Youtube)](https://youtu.be/onJEoO3QAfs)     |  **Order:** <br>- Buy '4 discount-priced product' add product from view detail page<br> **Payment method:** 'bank wire'  <br> **Delivery address:** 'My Address' <br> **Billing addres:** 'My Address' | Buy 4 discount-priced products of the correct size, color, and qty successfully with the order number.  |
| e2e_a07      | Test Function (Positive)    | [Test Step: Wiki](https://github.com/awika-varathon/automationpractice/wiki/test_cases-e2e_a07) <br> [Test Step: Video (Youtube)](https://youtu.be/hl10AY_OgkE)     |  **Order:** <br>- Buy '1 full-priced product' add product from ‘product card’ <br>- Buy '2 full-priced product' add product from view detail page <br> - Buy '3 discount-priced product' add product from quickview detail page <br>**Payment method:** 'check'  <br> **Delivery address:** 'Invoice Address' <br> **Billing addres:** 'My Address'   | Buy 6 full-priced products of the correct size, color, and qty successfully with the order number.   |

## Test Cases: Delete
### Delete: Website can delete product from 
<details>
<summary><b>Cart: </b>Clicking button ‘x’ of product in 'Cart'</summary>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/2bc8e17d-6192-49fe-806a-785f3b61a693" alt="delete-01" width="800"/>
</details>

<details>
<summary><b>Shopping Cart Summary: </b>Clicking button ‘trash’ of product in table</summary>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/2aa93475-ae28-4170-bcdd-c1e29c5d3260" alt="delete-02" width="800"/>
</details>

| Name  | Test Case Type | Test Step  |  Detail  |  Expected Result  | 
| ------------- |:-------------:|:-------------:|:-------------:|:-------------:|
| e2e_d01      | Test Function (Positive)    | [Test Step: Wiki](https://github.com/awika-varathon/automationpractice/wiki/test_cases-e2e_d01) <br> [Test Step: Video (Youtube)](https://youtu.be/AP_IwGA8NLI)     | **Order:** <br>- Buy '1 full-priced product' add product from ‘product card’ then delete product from ‘Cart’ <br>  | 'Cart' and 'Shopping Cart Summary' show no product selected.  |
| e2e_d02      | Test Function (Positive)    | [Test Step: Wiki](https://github.com/awika-varathon/automationpractice/wiki/test_cases-e2e_d02) <br> [Test Step: Video (Youtube)](https://youtu.be/FvtrdIuQZA4)     | **Order:** <br>- Buy '1 full-priced product' add product from ‘product card’ then delete product from 'Shopping Cart Summary' <br> |  'Cart' and 'Shopping Cart Summary' show no product selected. |
| e2e_d03      | Test Function (Positive)    | [Test Step: Wiki](https://github.com/awika-varathon/automationpractice/wiki/test_cases-e2e_d03) <br> [Test Step: Video (Youtube)](https://youtu.be/xhckYhV65o4)     | **Order:** <br>- 1st: Buy '1 full-priced product' add product from ‘product card’ <br>- 2nd: Buy '2 full-priced product' add product from view detail page <br>- Delete 1st product from 'Shopping Cart Summary'<br> **Payment method:** 'bank wire'  <br> **Delivery address:** 'My Address' <br> **Billing addres:** 'My Address'  |  Buy 2 full-priced products of the correct size, color, and qty successfully with the order number.  |
| e2e_d04      | Test Function (Positive)    | [Test Step: Wiki](https://github.com/awika-varathon/automationpractice/wiki/test_cases-e2e_d04) <br> [Test Step: Video (Youtube)](https://youtu.be/hgSL9ay8wV8)     | **Order:** <br>- 1st: Buy '1 full-priced product' add product from ‘product card’ <br>- 2nd: Buy '2 full-priced product' add product from view detail page <br>- Delete 1st product from 'Cart'<br> **Payment method:** 'bank wire'  <br> **Delivery address:** 'My Address' <br> **Billing addres:** 'My Address'  | Buy 2 full-priced products of the correct size, color, and qty successfully with the order number.   |

## Test Case: Edit
### Edit: Website can edit product from 
<details>
<summary><b>Shopping Cart Summary: </b>Edit prodect' qty by input or click icon of product in table</summary>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/284c0e70-da23-40b8-b142-243bac69343c" alt="edit-01" width="800"/>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/a052b140-c552-4d94-a33a-31ce89487950" alt="edit-02" width="800"/>
</details>

| Name  | Test Case Type | Test Step  |  Detail  |  Expected Result  | 
| ------------- |:-------------:|:-------------:|:-------------:|:-------------:|
| e2e_e01      | Test Function (Positive)    | [Test Step: Wiki](https://github.com/awika-varathon/automationpractice/wiki/test_cases-e2e_e01) <br> [Test Step: Video (Youtube)](https://youtu.be/u6ekzNhcJZY)     | **Order:** <br>- Buy '1 full-priced product' add product from ‘product card’ <br> - Edit product’s qty '1' to '3' from 'Shopping Cart Summary'<br> **Payment method:** 'bank wire'  <br> **Delivery address:** 'My Address' <br> **Billing addres:** 'My Address'   | Buy 3 full-priced products of the correct size, color, and qty successfully with the order number.   |
| e2e_e02      | Test Function (Positive)    | [Test Step: Wiki](https://github.com/awika-varathon/automationpractice/wiki/test_cases-e2e_e02) <br> [Test Step: Video (Youtube)](https://youtu.be/zV7UAupZdxE)     | **Order:** <br>- 1st: Buy '1 full-priced product' add product from ‘product card’ <br>- 2nd: Buy '3 full-priced product' add product from view detail page <br>- Edit 2nd product’s qty product’s qty '3' to '1' from 'Shopping Cart Summary'<br> **Payment method:** 'bank wire'  <br> **Delivery address:** 'My Address' <br> **Billing addres:** 'My Address'   |  Buy 2 full-priced products of the correct size, color, and qty successfully with the order number.  |