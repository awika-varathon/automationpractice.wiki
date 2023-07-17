## About Test Case
**Test Case:** e2e_a03

**Test Case Type:** Test Function (Positive) 

**Test Case Detail:**  
* **Order:** 
  - Buy '3 full-priced product' add product from quickview detail page
* **Payment method:** 'bank wire'
* **Delivery address:** 'My Address'
* **Billing addres:** 'My Address' 

**Expected Result:** Buy 3 full-priced products of the correct size, color, and qty successfully with the order number. 

<details>
<summary><b>Test Case Criteria</b></summary>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/6c48e87d-c9f1-4660-926b-fcf007f1af0f" alt="e2e_a03-test-case" width="1000"/>
</details>

## Test Step

**Test Step Video:** [Youtube](https://youtu.be/5N1XUJcDBqc)

**Test Step Image:**
<details>
<summary><b>1. Visit:</b> Visit 'Women' page.</summary>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/5f9aa937-9f0e-4a07-b0c2-f59d0f08bc8b" alt="e2e_a03-01" width="800"/>
</details>

<details>
<summary><b>2. View:</b> View product’s detail of ‘Faded Short Sleeve T-shirts’  by clicking product card's button 'Quickview'.</summary>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/47cdb263-0185-46fd-a68a-d906a155fd3b" alt="e2e_a03-02-01" width="800"/>
<br><b>Note: Image(2nd pic) was captured from test step video. When captured image(1st pic) from step in cypress open can't see iframe element.</b><br>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/9f77c7e8-9eb5-4450-9ec2-02191b1f5fda" alt="e2e_a03-03-01" width="800"/>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/b7e89ef2-8ff4-4506-b1d7-fd0d9ff8b1ab" alt="e2e_a03-03-02" width="800"/>

</details>

<details>
<summary><b>3. Add:</b> Select product color, size , and qty and add a product to 'Cart' by clicking button 'Add to cart'</summary>
<br><b>Note: Image(2nd pic) was captured from test step video. When captured image(1st pic) from step in cypress open can't see iframe element.</b><br>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/93d8b9a5-cb01-4f36-8558-01f0325040a1" alt="e2e_a03-04-01" width="800"/>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/d26ddada-65aa-4c7b-af8a-bb8a2a2df26f" alt="e2e_a03-04-02" width="800"/>
</details>

<details>
<summary><b>4. Cart:</b> Check 'Cart' detail and total that adding the product correctly and click 'Check Out' button to checkout the order.</summary>
<br><b>Order: 1</b><br>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/214f9140-6ec1-4a25-9696-453e81fb9731" alt="e2e_a03-05" width="800"/>
<br><b>Order: Total</b><br>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/5853e999-ea1b-4d4a-b5f9-64adf1c6958e" alt="e2e_a03-06" width="800"/>
</details>

<details>
<summary><b>5. Checkout Step1:</b> Check 'Shopping Cart Summary' order's detail and order's total are correct and click 'Proceed to checkout' button to checkout the order.</summary>
<br><b>Order: 1</b><br>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/c569642d-f726-4519-b47e-fc9fe3e87cb8" alt="e2e_a03-07" width="800"/>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/1b87f7d7-85be-4dd5-84f2-b165e90950bf" alt="e2e_a03-08" width="800"/>
<br><b>Order: Total</b><br>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/93442b52-9dd3-465d-889e-5b150b4ff3b2" alt="e2e_a03-09" width="800"/>
</details>

<details>
<summary><b>6. Checkout Step2:</b> Login with email address and password then click 'Sign in' button to sign in. Check login sucess after signin.</summary>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/9ae54ec9-6845-48ba-b0f9-e2e22c2833bc" alt="e2e_a03-10" width="800"/>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/4e382220-7ec7-4bc9-b176-43e0a0022f61" alt="e2e_a03-11" width="800"/>
</details>

<details>
<summary><b>7. Checkout Step3:</b> Select a delivery address and billing address as 'My Address'. Check the delivery address's detail and billing address's detail are correct then click 'Proceed to checkout' button to checkout the order.</summary>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/b46a5a36-8194-46c2-a8a6-eeae23d8d01c" alt="e2e_a03-12" width="800"/>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/6b97e21f-a897-44d4-8ccc-cac059230642" alt="e2e_a03-13" width="800"/>
</details>

<details>
<summary><b>8. Checkout Step4:</b> The new website finishes test with this step</summary>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/ca72ba73-0d0e-4979-abb7-f57eb539a6aa" alt="e2e_a03-14" width="800"/>
</details>