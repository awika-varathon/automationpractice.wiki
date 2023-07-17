## How To Run Test

#### 1. Open spec file `e2eTest.cy.js` in folder `cypress/e2e/` Set test case in e2eTestCaseArray based on [**test cases**](https://github.com/awika-varathon/automationpractice/wiki/test_cases) to loop test all test cases that set in array and save changes.
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/1b0a4884-d980-491a-bef0-d688af479445" alt="how-to-run-1" width="800"/>


#### 2. Run command 
<details>
<summary><b>Open Cypress: </b>by 'npx cypress open'. E2E Tesing >> Choose a browser as 'Chrome' Select 2e2 spec 'e2eTest.cy.js' to run spec >> Waiting for test results.</summary>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/b9271565-7c89-4a0e-9d6b-1bb5b3b511a3" alt="how-to-run-2" width="600"/>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/b94c5b36-5bd8-45e6-a03e-7e8c82285854" alt="how-to-run-3" width="600"/>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/b41d8abf-ab90-4810-92b2-cf4dca31a9c6" alt="how-to-run-4" width="600"/>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/d33d17d9-2732-4db8-a75a-cf5673a93cef" alt="how-to-run-5" width="600"/>
</details>

<details>
<summary><b>Run test from command: </b>by 'npm run test' >> Waiting for test results with video recording.</summary>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/5eb9d804-ffd5-4da6-b336-576233947f15" alt="how-to-run-6" width="800"/>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/183e611a-7066-4f17-b6ab-e57f96cd9105" alt="how-to-run-7" width="800"/>
</details>


## How To Set Test Case Criteria
After running the spec, `[1st it]` script will get the criteria value from the sheet the same name as the test case name that is set in e2eTestCaseArray in the Excel file name: `testCase_e2eTest.xlsx` in the folder: `cypress/fixtures/testCase` and convert the criteria value as an object array to control actions of each product order and check the product's detail and product total in 'Cart' and 'Shopping-Cart Summary' after each product order's action and total products order in 'Proceed to checkout' till Step 06. Order Confirmation.

<details>
<summary><b>1st it: </b>Get test case detail from Excel</summary>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/80927515-e261-459f-9cb5-2640e28b5557" alt="criterial-1" width="800"/>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/fd5aaefc-8524-4ad8-bb43-ec51e7a2b9db" alt="criterial-2" width="800"/>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/09a29a09-147c-4b43-956d-e538d14efd95" alt="criterial-3" width="800"/>
</details>

After that `[2nd it]` script will loop the object array 'orderLists' to do each product order's action as the set in criteria value which has 3 actions can do to the product are 'add', 'delete', and 'edit' and check this product detail and product total in 'Cart'. Then the last product order's action does 'Proceed to checkout'  to 'Shopping-Cart Summary' and checks the total products order >> selects a delivery address and an invoice address >> selects shipping >> selects payment and gets an order number from the order confirmation.

<details>
<summary><b>2nd it: </b>Start e2e test in website</summary>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/985c813e-2d19-4ba1-8d13-e4637a2bbb7a" alt="criterial-4" width="800"/>
</details>

***

### Test Cases Criteria: Based on [**test cases**](https://github.com/awika-varathon/automationpractice/wiki/test_cases) in the Excel file name: `testCase_e2eTest.xlsx` 

<details>
<summary><b>Test Case: Add (e2e_a01-e2e_a07) </b>Add products to cart (e.g. 1 product, 2 products, discount product) => Proceed to checkout to Shopping-Cart Summary</summary>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/14c2e660-aed0-4609-9c95-4f0fc6da8f34" alt="criterial-add" width="800"/>
![image](https://github.com/awika-varathon/automationpractice/assets/109526119/14c2e660-aed0-4609-9c95-4f0fc6da8f34)

</details>

<details>
<summary><b>Test Case: Delete (e2e_d01-e2e_d04) </b>Add products to cart and delete added products in cart => Proceed to checkout to Shopping-Cart Summary</summary>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/e74c5038-0753-41ea-8cde-63fe760985f2" alt="criterial-delete" width="800"/>
</details>

<details>
<summary><b>Test Case: Edit (e2e_e01-e2e_e02) </b>Add products to cart => Proceed to checkout to Shopping-Cart Summary => Edit products in Shopping-Cart Summary's table</summary>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/beadc0e0-b43d-4e7c-bc6d-470e03bd4195" alt="criterial-edit" width="800"/>
</details>

***

### Test Cases Criteria: Criteria Keys & Sample Values 

**[*]** Means referencing this product's detail from file `produce_detail_db` (.json and .xlsx) 

* **action: (Required)** Action of this product order (e.g. 'add')
  * **add:** Add this product
  * **edit:** Edit this 'orderNo' product **[Can't do if hasn't added product yet or product order is 0]**
  * **delete:**  Delete this 'orderNo' product **[Can't do if hasn't added product yet or product order is 0]**
* **orderNo:** This product order's no (e.g. '1')
  * **For action 'Add':** Using as the product order's no.    
  * **For action 'Delete' and  'Edit' :** Using to refer which the added product order's no to delete or edit. 
* **id: (Required)** This product's id from [*]. Have to set an id because some products have the same name which can't select product on website with product's name only. (e.g. '3')
* **name: (Required)** This product's name from [*]. (e.g. 'Printed Dress')
* **qty: (Required)** This product order's final qty after 'Add' or 'Edit' action. (e.g. '1')
* **size: (Required)** This product's size from [*]. (e.g. 'S')
* **color: (Required)** This product's color from [*]. (e.g. 'Orange') 
* **orderFrom: (Optional)**  For Action 'Add' only, add this order from the page name by
  * **visitPage['Page Name']** Visit page (e.g. 'visitPage[Dresses]') 
  * **clickMenu['Page Name']** Click menu to page (e.g. 'clickMenu[Dresses]') 
* **addToCartFrom: (Optional)** For Action 'Add' only, add this product to the cart from (e.g. 'card') 
  * **card**   Add by clicking the button 'Add To Cart' from the product card.
  * **more** Add by clicking the button 'More' from the product card then click the button 'Add To Cart' on the view detail page.
  * **quickview** Add by clicking the button 'Quickview' from the product card then clicks the button 'Add To Cart' on the quick view popup. 
* **proceedToCheckoutFrom (Optional)**(Last product order only) Do proceed to checkout from (e.g. 'addProductWindow') 
  * **addProductWindow** Click the button 'Proceed to checkout' from the popup after adding a product (The new website can't do anymore. [Ref.](https://github.com/awika-varathon/automationpractice/wiki/Website-Element-Guide#popup-after-adding-a-product)
  * **cartHeader** Click the button 'Check out' from 'Cart'
  * **''** If the last product order sets as blank and not already on 'Shopping-Cart Summary' page, scripts will auto do proceed to checkout from click the button 'Check out' from 'Cart'
* **deletedThisOrderFrom (Optional)** For Action 'Delete' only, delete this product order's no from (e.g. 'cartHeader') 		
  * **cartHeader** Click the button ‘x’ of this product in 'Cart'
  * **shoppingCartSummary** Click the button ‘trash’ of this product in the summary table in Shopping-Cart Summary page.
* **editThisOrderQtyFrom (Optional)** Edit this product's qty. If action is 'Add', editing this product's qty before adding product to 'Cart'. If action is 'Edit', editing this product's qty of this product in the summary table in Shopping-Cart Summary page. (e.g. 'productDetailIcon[3], productDetailIcon[2], productDetailInput[3]')	
  * **For Action 'Add', productDetailInput['Edit qty']:**  Edit this product's qty by typing inpuy box before adding product to 'Cart'.
  * **For Action 'Add', productDetailIcon['Edit qty']':**  Edit this product's qty by clicking icon qty button before adding product to 'Cart'.
  * **For Action 'Edit', shopingCartSummaryInput['Edit qty']:**  Edit this product's qty by typing inpuy box in the summary table.
  * **For Action 'Edit', shopingCartSummaryIcon['Edit qty']':**  Edit this product's qty by clicking icon qty button in the summary table.
* **paymentMethod (Required 1st product order)** Select a payment method in Step 05. Payment. which is 'bank wire' or 'check' (e.g. 'bank wire') 	
* **deliveryAddress (Required 1st product order)** Select a delivery address in Step Step 03. Address. which is 'My Address' or 'Invoice Address' (e.g. 'My Address') 	
* **invoiceAddress (Required 1st product order)** Select a invoice address in Step Step 03. Address. which is 'My Address' or 'Invoice Address' (e.g. 'My Address') 	







