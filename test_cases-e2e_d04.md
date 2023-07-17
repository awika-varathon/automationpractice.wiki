## About Test Case
**Test Case:** e2e_d04

**Test Case Type:** Test Function (Positive) 

**Test Case Detail:**  
* **Order:** 
  - 1st: Buy '1 full-priced product' add product from ‘product card
  - 2nd: Buy '2 full-priced product' add product from view detail page 
  - Delete 1st product from 'Cart'
* **Payment method:** 'bank wire' 
* **Delivery address:** 'My Address' 
* **Billing addres:** 'My Address'  

**Expected Result:** Buy 2 full-priced products of the correct size, color, and qty successfully with the order number. 

<details>
<summary><b>Test Case Criteria</b></summary>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/a43e7d92-87f3-4b04-8d19-18cf485ed98e" alt="e2e_d04-test-case" width="1000"/>
</details>

## Test Step

**Test Step Video:** [Youtube](https://youtu.be/hgSL9ay8wV8)

**Test Step Image:**
<details>
<summary><b>1. Visit:</b> Visit 'Women' page.</summary>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/7221ea9f-d548-475d-a488-b74dc33a6141" alt="e2e_d04-01" width="800"/>
</details>

<details>
<summary><b>2. Add:</b> Add a product ‘Printed Dress’ to 'Cart' by clicking product card's button 'Add To Cart'.</summary>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/e7d9ea95-7d06-4b1c-a564-75f631aef8e8" alt="e2e_d04-02" width="800"/>
</details>

<details>
<summary><b>3. Cart:</b> Check 'Cart' detail and total that adding the 1st product correctly.</summary>
<br><b>Order: 1</b><br>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/35a195f9-b5e5-4d8f-ae30-404943c9b2c1" alt="e2e_d04-03" width="800"/>
<br><b>Order: Total</b><br>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/c74ae3d5-07b4-4f43-993b-4fb54b45fb3c" alt="e2e_d04-04" width="800"/>
</details>

<details>
<summary><b>4. View:</b> Visit 'Women' page and view product’s detail of ‘Faded Short Sleeve T-shirts’  by clicking product card's button 'More'.</summary>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/77245fea-5929-442f-b7f5-771b90522540" alt="e2e_d04-05" width="800"/>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/9f61a11c-dab4-4424-92af-710d3a7fa691" alt="e2e_d04-06" width="800"/>
</details>

<details>
<summary><b>5. Add:</b> Select product color, size , and qty and add a product to 'Cart' by clicking button 'Add to cart'</summary>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/ee46d006-91f3-4987-8948-0352ac097217" alt="e2e_d04-07" width="800"/>
</details>

<details>
<summary><b>6. Cart:</b> Check 'Cart' detail and total that adding 2nd the product correctly.</summary>
<br><b>Order: 1</b><br>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/092e99dd-2580-48d7-94b2-87da44ab9653" alt="e2e_d04-08" width="800"/>
<br><b>Order: 2</b><br>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/f531e248-48ef-45cc-b4ca-f5ffa2b3fe93" alt="e2e_d04-09" width="800"/>
<br><b>Order: Total</b><br>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/325401e7-941d-4ed9-89ed-d06eb739bd93" alt="e2e_d04-10" width="800"/>
</details>

<details>
<summary><b>7. Delete:</b> Delete selected 1st product from ‘Cart’ by click button ‘x’</summary>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/53876d85-3088-49d7-b6c5-f5de4c4c6246" alt="e2e_d04-11" width="800"/>
</details>

<details>
<summary><b>8. Cart:</b> Check 'Cart' detail and total are correct with 2nd product only and click 'Check Out' button to checkout the order.</summary>
<br><b>Order: 1</b><br>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/b0b17746-0aca-44d4-b4e3-f4790cf05c0f" alt="e2e_d04-12" width="800"/>
<br><b>Order: Total</b><br>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/975baffd-e9eb-465d-8cdb-c4145b265bbf" alt="e2e_d04-13" width="800"/>
</details>

<details>
<summary><b>9. Checkout Step1:</b> Check 'Shopping Cart Summary' order's detail and order's total are correct with 2nd product only and click 'Proceed to checkout' button to checkout the order.</summary>
<br><b>Order: 1</b><br>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/4766af7b-0769-49b4-ae38-c0112651cae2" alt="e2e_d04-14-01" width="800"/>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/6021e90f-7cb9-49de-97a5-ff6badadabf3" alt="e2e_d04-14-02" width="800"/>
<br><b>Order: Total</b><br>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/ea05fe21-5817-4810-a576-2293d5ceff53" alt="e2e_d04-15" width="800"/>
</details>

<details>
<summary><b>10. Checkout Step2:</b> Login with email address and password then click 'Sign in' button to sign in. Check login sucess after signin.</summary>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/7f143e54-53e6-47fd-a41c-f9aafa620268" alt="e2e_d04-16" width="800"/>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/335215d8-df2d-4aca-a79f-76e3ab79bfaf" alt="e2e_d04-17" width="800"/>
</details>

<details>
<summary><b>11. Checkout Step3:</b> Select a delivery address and billing address as 'My Address'. Check the delivery address's detail and billing address's detail are correct then click 'Proceed to checkout' button to checkout the order.</summary>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/1cb942c3-ee92-4907-8f78-494385c46067" alt="e2e_d04-18" width="800"/>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/8a19d780-8081-4fd3-919a-025c501ab459" alt="e2e_d04-19" width="800"/>
</details>

<details>
<summary><b>12. Checkout Step4:</b> The new website finishes test with this step</summary>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/6560d00a-3bdb-4e78-afda-7a94d1c6bbc2" alt="e2e_d04-20" width="800"/>
</details>
