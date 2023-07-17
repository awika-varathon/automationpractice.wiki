## About Test Case
**Test Case:** e2e_a07

**Test Case Type:** Test Function (Positive) 

**Test Case Detail:**  
* **Order:** 
  - Buy '1 full-priced product' add product from ‘product card’ 
  - Buy '2 full-priced product' add product from view detail page
  - Buy '3 discount-priced product' add product from quickview detail page 
* **Payment method:** 'bank wire'
* **Delivery address:** 'Invoice Address' 
* **Billing addres:** 'My Address'  

**Expected Result:** Buy 6 full-priced products of the correct size, color, and qty successfully with the order number. 

<details>
<summary><b>Test Case Criteria</b></summary>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/af690b63-4006-4a78-802f-f9469364bb34" alt="e2e_a07-test-case" width="1000"/>
</details>

## Test Step

**Test Step Video:** [Youtube](https://youtu.be/hl10AY_OgkE)

**Test Step Image:**
<details>
<summary><b>1. Visit:</b> Visit 'Women' page.</summary>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/68cea2f0-0179-4604-a504-d985fbf4c106" alt="e2e_a07-01" width="800"/>
</details>

<details>
<summary><b>2. Add:</b> Add a product ‘Printed Dress’ to 'Cart' by clicking product card's button 'Add To Cart'.</summary>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/ebac24b5-b6ef-4ac3-8bec-cd0ff6fe31a6" alt="e2e_a07-02" width="800"/>
</details>

<details>
<summary><b>3. Cart:</b> Check 'Cart' detail and total that adding the 1st product correctly.</summary>
<br><b>Order: 1</b><br>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/443a69b1-b683-4049-85db-cfd7dfdfaecc" alt="e2e_a07-03" width="800"/>
<br><b>Order: Total</b><br>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/7656142c-a6ab-46fa-8c12-af7a2c37349c" alt="e2e_a07-04" width="800"/>
</details>

<details>
<summary><b>4. View:</b> Visit 'Women' page and view product’s detail of ‘Faded Short Sleeve T-shirts’ by clicking product card's button 'More'.</summary>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/b2b3457c-fdc2-4dcf-a8c4-6e1198ebfcd0" alt="e2e_a07-05" width="800"/>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/af048881-b570-46a4-9ca3-10f8f5972042" alt="e2e_a07-06" width="800"/>
</details>

<details>
<summary><b>5. Add:</b> Select product color, size , and qty and add a product to 'Cart' by clicking button 'Add to cart'</summary>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/d5edc437-48d1-47ea-8de3-c0e07000caf0" alt="e2e_a07-07" width="800"/>
</details>

<details>
<summary><b>6. Cart:</b> Check 'Cart' detail and total that adding 2nd the product correctly.</summary>
<br><b>Order: 1</b><br>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/4dc3c78f-d3e1-453f-a96a-c98b6a9b701b" alt="e2e_a07-08" width="800"/>
<br><b>Order: 2</b><br>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/f9093a07-1140-48f9-af0d-13b55d6976e6" alt="e2e_a07-09" width="800"/>
<br><b>Order: Total</b><br>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/6ecff643-38b2-4212-98d0-3cc2b3f9b568" alt="e2e_a07-10" width="800"/>
</details>

<details>
<summary><b>7. View:</b> Visit ‘Dress' page and view product’s detail of ‘Printed Summer Dress’  by clicking product card's button 'Quickview'.</summary>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/7f08a60a-e571-410c-aee6-173cd8bc310d" alt="e2e_a07-11" width="800"/>
<br><b>Note: Image(2nd pic) was captured from test step video. When captured image(1st pic) from step in cypress open can't see iframe element.</b><br>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/9ac7e4eb-095f-4608-b2f1-9265b9cf8acc" alt="e2e_a07-12-01" width="800"/>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/348cacb8-71f9-4a44-8da3-d483ae77af7a" alt="e2e_a07-12-01" width="800"/>
</details>

<details>
<summary><b>8. Add:</b> Select product color, size , and qty and add a product to 'Cart' by clicking button 'Add to cart'</summary>
<br><b>Note: Image(2nd pic) was captured from test step video. When captured image(1st pic) from step in cypress open can't see iframe element.</b><br>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/b61c56ef-71e5-4531-9ee6-07a80951f0a4" alt="e2e_a07-13-01" width="800"/>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/f21b55f3-036d-48ea-93dc-8a8db9dca8bb" alt="e2e_a07-13-02" width="800"/>
</details>

<details>
<summary><b>9. Cart:</b> Check 'Cart' detail and total that adding 3rd the product correctly and click 'Check Out' button to checkout the order.</summary>
<br><b>Order: 1</b><br>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/cf3c207b-ca6e-4ed4-bd18-9c422172d946" alt="e2e_a07-14" width="800"/>
<br><b>Order: 2</b><br>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/4ab42ef6-b1e1-47d7-9e5b-89c1a72a8cc1" alt="e2e_a07-15" width="800"/>
<br><b>Order: 3</b><br>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/0cc287f3-4910-4217-b6ef-b1fe12ddf333" alt="e2e_a07-16" width="800"/>
<br><b>Order: Total</b><br>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/d7c417dd-0be2-409b-ba8a-bee07f661334" alt="e2e_a07-17" width="800"/>
</details>

<details>
<summary><b>10. Checkout Step1:</b> Check 'Shopping Cart Summary' order's detail and order's total are correct and click 'Proceed to checkout' button to checkout the order.</summary>
<br><b>Order: 1</b><br>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/0bda7141-268a-40a9-8805-2abfd05e4bdc" alt="e2e_a07-18-01" width="800"/>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/36eaaa94-73f6-45a2-8fc4-606fc79de0b5" alt="e2e_a07-18-02" width="800"/>
<br><b>Order: 2</b><br>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/0da9ca7f-c364-43e8-b076-d66a5f182fa3" alt="e2e_a07-19-01" width="800"/>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/695285bd-352b-4c60-ab37-34c579d5edaa" alt="e2e_a07-19-02" width="800"/>
<br><b>Order: 3</b><br>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/b83c5899-7ef2-4977-bbe0-25350be79729" alt="e2e_a07-20-01" width="800"/>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/016f3ce8-bc97-4216-920e-7f08cdb73e83" alt="e2e_a07-20-02" width="800"/>
<br><b>Order: Total</b><br>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/342b3382-fc9c-4423-8264-c4999b240003" alt="e2e_a07-21" width="800"/>
</details>

<details>
<summary><b>11. Checkout Step2:</b> Login with email address and password then click 'Sign in' button to sign in. Check login sucess after signin.</summary>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/10439802-1ece-450d-a276-d250a8f7822a" alt="e2e_a07-22" width="800"/>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/49277ae3-fc17-47ae-b3bb-1140c709eb15" alt="e2e_a07-23" width="800"/>
</details>

<details>
<summary><b>12. Checkout Step3:</b> Select a delivery address as 'Invoice Address' and billing address as 'My Address'. Check the delivery address's detail and billing address's detail are correct then click 'Proceed to checkout' button to checkout the order.</summary>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/a98f60d0-2148-49f3-9e67-a016d39beb39" alt="e2e_a07-24" width="800"/>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/388fb434-2a9a-437c-8532-7815590dd24e" alt="e2e_a07-25" width="800"/>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/28bdd4fe-34bb-4e99-b793-37978c3044df" alt="e2e_a07-26" width="800"/>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/4eef59e2-ed6f-45d9-ab23-2e522e3442e8" alt="e2e_a07-27" width="800"/>
</details>

<details>
<summary><b>13. Checkout Step4:</b> The new website finishes test with this step</summary>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/5f266d56-4614-402e-a68b-3ceaa48b2cb8" alt="e2e_a07-28" width="800"/>
</details>
