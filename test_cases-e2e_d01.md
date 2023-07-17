## About Test Case
**Test Case:** e2e_d01

**Test Case Type:** Test Function (Positive) 

**Test Case Detail:**  
* **Order:** 
  - Buy '1 full-priced product' add product from ‘product card’ then delete product from ‘Cart’ 
* **Payment method:** '-'
* **Delivery address:** '-' 
* **Billing addres:** '-'  

**Expected Result:** 'Cart' and 'Shopping Cart Summary' show no product selected.

<details>
<summary><b>Test Case Criteria</b></summary>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/730213f1-f570-4b0d-ba49-b1cc80ed4e57" alt="e2e_d01-test-case" width="1000"/>
</details>


## Test Step

**Test Step Video:** [Youtube](https://youtu.be/AP_IwGA8NLI)

**Test Step Image:**
<details>
<summary><b>1. Visit:</b> Visit 'Women' page.</summary>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/e8f5fde1-884d-488a-93ac-878214bd598b" alt="e2e_d01-01" width="800"/>
</details>

<details>
<summary><b>2. Add:</b> Add a product ‘Printed Dress’ to 'Cart' by clicking product card's button 'Add To Cart'.</summary>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/b2a9f787-83b3-409e-8619-d3518335422b" alt="e2e_d01-02" width="800"/>
</details>

<details>
<summary><b>3. Cart:</b> Check 'Cart' detail and total that adding the product correctly.</summary>
<br><b>Order: 1</b><br>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/d65497f5-8083-4e27-8eb1-203a0df0c3c2" alt="e2e_d01-03" width="800"/>
<br><b>Order: Total</b><br>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/96144ad6-987b-43e2-8856-5e54274a75cf" alt="e2e_d01-04" width="800"/>
</details>

<details>
<summary><b>4. Delete:</b> Delete selected product from ‘Cart’ by click button ‘x’</summary>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/2bc8e17d-6192-49fe-806a-785f3b61a693" alt="e2e_d01-05" width="800"/>
</details>

<details>
<summary><b>5. Cart:</b> Check 'Cart' detail and total that no product selected and click 'Check Out' button to checkout the order.</summary>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/bf9264e2-4422-410b-bcf5-9eb3a3f60f46" alt="e2e_d01-06" width="800"/>
</details>

<details>
<summary><b>6. Checkout Step1:</b> Check 'Shopping Cart Summary' that no product selected.</summary>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/3a5408a0-0011-46b1-b93f-694658d915fa" alt="e2e_d01-07" width="800"/>
</details>