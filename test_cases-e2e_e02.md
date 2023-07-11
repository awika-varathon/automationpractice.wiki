## About Test Case
**Test Case:** e2e_e02

**Test Case Type:** Test Function (Positive) 

**Test Case Detail:**  
* **Order:** 
  - 1st: Buy '1 full-priced product' add product from ‘product card’ 
  - 2nd: Buy '3 full-priced product' add product from view detail page
  - Edit 2nd product’s qty product’s qty '3' to '1' from 'Shopping Cart Summary'
* **Payment method:** 'bank wire' 
* **Delivery address:** 'My Address' 
* **Billing addres:** 'My Address'  

**Expected Result:** Buy 2 full-priced products of the correct size, color, and qty successfully with the order number. 

<details>
<summary><b>Test Case Criteria</b></summary>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/edf904ef-d64b-45b5-b9f7-4b9c1ebdc61e" alt="e2e_e02-test-case" width="1000"/>
</details>

## Test Step

**Test Step Video:** [Youtube](https://youtu.be/zV7UAupZdxE)

**Test Step Image:**
<details>
<summary><b>1. Visit:</b> Visit 'Women' page.</summary>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/96b1da9e-4484-4f2f-bd11-34ef0abe16e2" alt="e2e_e02-01" width="800"/>
</details>

<details>
<summary><b>2. Add:</b> Add a product ‘Printed Dress’ to 'Cart' by clicking product card's button 'Add To Cart'.</summary>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/541d4720-742b-4e47-9342-34cc956ce252" alt="e2e_e02-02" width="800"/>
</details>

<details>
<summary><b>3. Cart:</b> Check 'Cart' detail and total that adding the 1st product correctly.</summary>
<br><b>Order: 1</b><br>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/4e115d7e-b01f-4b17-8102-46e7d34e8f24" alt="e2e_e02-03" width="800"/>
<br><b>Order: Total</b><br>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/512f848f-57a8-4f3f-a92f-c2e81eb4c60b" alt="e2e_e02-04" width="800"/>
</details>

<details>
<summary><b>4. View:</b> Visit 'Women' page and view product’s detail of ‘Faded Short Sleeve T-shirts’ by clicking product card's button 'More'.</summary>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/28d3e214-8f11-467b-92c8-29cd9bedb314" alt="e2e_e02-05" width="800"/>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/4c2d5d00-9fdd-49db-8d2a-8e4ab41ab22f" alt="e2e_e02-06" width="800"/>
</details>

<details>
<summary><b>5. Add:</b> Select product color, size , and qty and add a product to 'Cart' by clicking button 'Add to cart'</summary>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/ad6cd838-1f18-4af0-a36c-96d81fc07f7b" alt="e2e_e02-07" width="800"/>
</details>

<details>
<summary><b>6. Cart:</b> Check 'Cart' detail and total that adding 2nd the product correctly and click 'Check Out' button to checkout the order.</summary>
<br><b>Order: 1</b><br>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/6670f025-fc6b-4648-bda3-0cf44eb5b129" alt="e2e_e02-08" width="800"/>
<br><b>Order: 2</b><br>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/46617d7d-7c23-4367-8466-6723cf21ca31" alt="e2e_e02-09" width="800"/>
<br><b>Order: Total</b><br>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/2ef08e53-bffb-42c8-a022-0cfd37b359ea" alt="e2e_e02-10" width="800"/>
</details>

<details>
<summary><b>7. Edit:</b> Edit 2nd product’s qty from ‘3’ to ‘1’ from ‘Shopping Cart Summary'</summary>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/2305c643-3056-4601-abe9-077b9c1be8f7" alt="e2e_e02-11-01" width="800"/>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/bd4c6167-2ccd-429e-be5f-f4e1b10cf53b" alt="e2e_e02-11-02" width="800"/>
</details>

<details>
<summary><b>8. Checkout Step1:</b> Check 'Shopping Cart Summary' order's detail and order's total are correct from editing product’s qty.</summary>
<br><b>Order: 1</b><br>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/347a466a-c123-4a9b-875d-a34cbbcd6a14" alt="e2e_e02-12-01" width="800"/>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/06062370-cd32-4ba2-8bca-27c82fb8ec86" alt="e2e_e02-12-02" width="800"/>
<br><b>Order: 2</b><br>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/2df20b0e-ea88-43a2-b2fa-da459751e409" alt="e2e_e02-13-01" width="800"/>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/582ded76-828f-4f5b-a07d-a6e20365db52" alt="e2e_e02-13-02" width="800"/>
<br><b>Order: Total</b><br>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/4cfc7b9c-99aa-46d0-9cd5-de6e82f943fe" alt="e2e_e02-14" width="800"/>
</details>

<details>
<summary><b>9. Cart:</b> Check 'Cart' detail and total are correct from editing product’s qty and click 'Process to checkout' button to checkout the order.</summary>
<br><b>Order: 1</b><br>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/32c2ae70-d8fb-412e-9dba-976c7905c92e" alt="e2e_e02-15" width="800"/>
<br><b>Order: 2</b><br>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/c73758a7-487b-4957-a717-20c2434e99a3" alt="e2e_e02-16" width="800"/>
<br><b>Order: Total</b><br>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/5a7ec796-dcd5-4aef-983e-b2283702fa98" alt="e2e_e02-17" width="800"/>
</details>

<details>
<summary><b>10. Checkout Step2:</b> Login with email address and password then click 'Sign in' button to sign in. Check login sucess after signin.</summary>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/806922f9-fe83-49e7-a2ba-b4b87187d1ca" alt="e2e_e02-18" width="800"/>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/4df4ee9a-9b2d-471b-beff-ffcebf45edff" alt="e2e_e02-19" width="800"/>
</details>

<details>
<summary><b>11. Checkout Step3:</b> Select a delivery address and billing address as 'My Address'. Check the delivery address's detail and billing address's detail are correct then click 'Process to checkout' button to checkout the order.</summary>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/27c69674-180e-4731-a88c-1cd770373a8d" alt="e2e_e02-20" width="800"/>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/e91433ec-4a6f-49f4-9c35-b7d826d76828" alt="e2e_e02-21" width="800"/>
</details>

<details>
<summary><b>12. Checkout Step4:</b> The new website finishes test with this step</summary>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/0ce4d225-3b21-4242-9fc7-4451129c5efc" alt="e2e_e02-22" width="800"/>
</details>

