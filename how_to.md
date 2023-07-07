## How To Run Test

1. Open spec file `e2eTest.cy.js` in folder `cypress/e2e/` Set test case in e2eTestCaseArray based on [**test cases**](https://github.com/awika-varathon/automationpractice/wiki/test_cases) to loop test all test cases that set in array and save changes.
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/1b0a4884-d980-491a-bef0-d688af479445" alt="how-to-run-1" width="800"/>

2. Run command 
* **Open Cypress**: by `npx cypress open`. E2E Tesing > Choose a browser as `Chrome` Select 2e2 spec `e2eTest.cy.js` to run spec. Wait for test result.
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/b9271565-7c89-4a0e-9d6b-1bb5b3b511a3" alt="how-to-run-2" width="600"/>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/b94c5b36-5bd8-45e6-a03e-7e8c82285854" alt="how-to-run-3" width="600"/>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/b41d8abf-ab90-4810-92b2-cf4dca31a9c6" alt="how-to-run-4" width="600"/>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/d33d17d9-2732-4db8-a75a-cf5673a93cef" alt="how-to-run-4" width="600"/>

* **Run Test from command**: by `npm run test`. Wait for test result with 
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/5eb9d804-ffd5-4da6-b336-576233947f15" alt="how-to-run-6" width="800"/>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/183e611a-7066-4f17-b6ab-e57f96cd9105" alt="how-to-run-7" width="800"/>

## Set Test Criteria
After running spec, (1st it) script will get criteria to control actions of each product order from the excel file `testCase_e2eTest.xlsx` in folder `cypress/fixtures/testCase` 

<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/80927515-e261-459f-9cb5-2640e28b5557" alt="criterial-1" width="800"/>

From the sheet the same name as the test case name that is set in e2eTestCaseArray. After that (2nd it) script will do action as the set value in criteria from row by row means product by product which has 3 actions can do to the product are 'add', 'delete', and 'edit'. Then the last order does 'Process to checkout' to checkout all products as a return with the order number. (Note: The New website will stop only Step 3: Address)

<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/6bdd5f8b-307e-4699-8108-906a1e6b113c" alt="criterial-1" width="800"/>

### Test Case: Add (e2e_a01-e2e_a07)
* Add products to cart (e.g. 1 product, 2 products, discount product) => checkout
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/be90dcb5-e59a-4737-8a5f-c621c5451c08" alt="criterial-1" width="800"/>

### Test Case: Delete (e2e_d01-e2e_d04)
* Add products to cart and delete added products in cart => checkout
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/c788de62-c103-470c-9924-892c2cbda7fc" alt="criterial-1" width="800"/>


### Test Case: Edit (e2e_e01-e2e_e02)
* Add products to cart and edit added products in cart => checkout
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/362882fc-8b43-4363-96e8-18bb871dda27" alt="criterial-1" width="800"/>

### Test Case: Criteria Keys & Values 

* **action:** 
  * **add:** 
  * **edit:** 
  * **delete:** 
* **orderNo:** 1
* **id:**  3
* **name:** 'Printed Dress
* **qty:** 1
* **size:** 2
* **color:** orange
* **orderFrom:** 
  * **visitPage[Dresses]**
  * **visitSubPage[Casual Dresses]**
  * **clickMenu[Dresses]**
  * **clickSubMenu[Casual Dresses]**
  * **search**
* **addToCartFrom** 	
  * **card**
  * **quickview**
  * **more**
* **processToCheckoutFrom**	
  * **addProductWindow**
  * **cartHeader**
  * **'' <= means not checkout**
* **deletedThisOrderFrom**	
  * **cartHeader**
  * **shoppingCartSummary**
  * **'' <= means not deleted**
* **editThisOrderQtyFrom**	
  * **['productDetailInput[2]', 'productDetailIcon[2]'**   
  * **'shopingCartSummaryInput[1]', 'shopingCartSummaryIcon[1]']**
  * **[] <= means not edit**
* **paymentMethod**	
  * **bank wire**  
  * **check**
* **deliveryAddress**	
  * **My Address**
  * **Invoice Address**
* **invoiceAddress**
  * **My Address**
  * **Invoice Address**





