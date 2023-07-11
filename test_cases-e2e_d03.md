## About Test Case
**Test Case:** e2e_d03

**Test Case Type:** Test Function (Positive) 

**Test Case Detail:**  
* **Order:** 
  - 1st: Buy '1 full-priced product' add product from ‘product card
  - 2nd: Buy '2 full-priced product' add product from view detail page 
  - Delete 1st product from 'Shopping Cart Summary'
* **Payment method:** 'bank wire' 
* **Delivery address:** 'My Address' 
* **Billing addres:** 'My Address'  

**Expected Result:** Buy 2 full-priced products of the correct size, color, and qty successfully with the order number. 

<details>
<summary><b>Test Case Criteria</b></summary>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/07299a0c-b68f-4933-9b5f-02fecd260d2f" alt="e2e_d03-test-case" width="1000"/>
</details>

## Test Step

**Test Step Video:** [Youtube](https://youtu.be/xhckYhV65o4)

**Test Step Image:**
<details>
<summary><b>1. Visit:</b> Visit 'Women' page.</summary>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/490ed096-d32c-43dd-8657-11671ee29145" alt="e2e_d03-01" width="800"/>
</details>

<details>
<summary><b>2. Add:</b> Add a product ‘Printed Dress’ to 'Cart' by clicking product card's button 'Add To Cart'.</summary>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/3760b696-935b-4d2d-bba0-73549b392831" alt="e2e_d03-02" width="800"/>
</details>

<details>
<summary><b>3. Cart:</b> Check 'Cart' detail and total that adding the 1st product correctly.</summary>
<br><b>Order: 1</b><br>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/20a2298d-b430-453a-90c8-99c8f4444a98" alt="e2e_d03-03" width="800"/>
<br><b>Order: Total</b><br>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/3f89ed15-0a28-46b6-b41f-d8030e80623f" alt="e2e_d03-04" width="800"/>
</details>

<details>
<summary><b>4. View:</b> Visit 'Women' page and view product’s detail of ‘Faded Short Sleeve T-shirts’  by clicking product card's button 'More'.</summary>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/b8b62e8c-9019-4356-89cd-91eb14a582bc" alt="e2e_d03-05" width="800"/>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/6b0e7851-d72a-44c7-ba24-74af6ec255a8" alt="e2e_d03-06" width="800"/>
</details>

<details>
<summary><b>5. Add:</b> Select product color, size , and qty and add a product to 'Cart' by clicking button 'Add to cart'</summary>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/9c0cb663-ff19-4f09-aec1-f18b9aea4d13" alt="e2e_d03-07" width="800"/>
</details>

<details>
<summary><b>6. Cart:</b> Check 'Cart' detail and total that adding 2nd the product correctly and click 'Check Out' button to checkout the order.</summary>
<br><b>Order: 1</b><br>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/2ba3fc0a-e46e-41b6-90d7-0ad0363803c0" alt="e2e_d03-08" width="800"/>
<br><b>Order: 2</b><br>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/5e5cfcad-e666-4310-8128-492e05ae3679" alt="e2e_d03-09" width="800"/>
<br><b>Order: Total</b><br>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/2ac24d07-73de-4075-b705-acac77655ca0" alt="e2e_d03-10" width="800"/>
</details>

<details>
<summary><b>7. Delete:</b> Delete 1st product from ‘'Shopping Cart Summary'  by click button ‘trash’</summary>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/3bec757e-9a16-4cea-8220-d1d863365c46" alt="e2e_d03-11" width="800"/>
</details>

<details>
<summary><b>8. Checkout Step1:</b> Check 'Shopping Cart Summary' order's detail and order's total are correct with 2nd product only. </summary>
<br><b>Order: 1</b><br>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/dff615e2-6a2e-4b2b-842b-ac741520a01b" alt="e2e_d03-12-01" width="800"/>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/1e8d235b-f399-4069-8a99-fadb16825c46" alt="e2e_d03-12-02" width="800"/>
<br><b>Order: Total</b><br>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/9baf8737-3895-4b66-bfd0-b3fa0a111761" alt="e2e_d03-13" width="800"/>
</details>

<details>
<summary><b>10. Cart:</b> Check 'Cart' detail and total are correct with 2nd product only and click 'Process to checkout' button to checkout the order.</summary>
<br><b>Order: 1</b><br>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/5af0ae13-c267-4f17-9134-82bc5495d3d7" alt="e2e_d03-14" width="800"/>
<br><b>Order: Total</b><br>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/ac0d2686-06ac-448c-a821-7bc3a4e650f1" alt="e2e_d03-15" width="800"/>
</details>

<details>
<summary><b>11. Checkout Step2:</b> Login with email address and password then click 'Sign in' button to sign in. Check login sucess after signin.</summary>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/15120ad2-afcb-4085-8c91-d0ec90e63ebd" alt="e2e_d03-16" width="800"/>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/8f74ce38-562e-4d8a-8d79-b17005124eab" alt="e2e_d03-17" width="800"/>
</details>

<details>
<summary><b>12. Checkout Step3:</b> Select a delivery address and billing address as 'My Address'. Check the delivery address's detail and billing address's detail are correct then click 'Process to checkout' button to checkout the order.</summary>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/873572d5-2d76-4d9d-aaa2-f8743928c102" alt="e2e_d03-18" width="800"/>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/64d69715-32fc-47f7-b031-a482caeae8be" alt="e2e_d03-19" width="800"/>
</details>

<details>
<summary><b>13. Checkout Step4:</b> The new website finishes test with this step</summary>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/7ee94c33-a4f4-4c76-bbcd-3da02e11c419" alt="e2e_d03-20" width="800"/>
</details>