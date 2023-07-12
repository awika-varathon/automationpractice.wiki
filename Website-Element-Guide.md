## Website Element Guide
**About:** At the beginning of the project, the old website ( [automationpractice.com](http://www.automationpractice.com/)) had limited access during running test scripts API and the website showed limited messages which couldn't continue developing and testing the e2e test case in each step and had to wait until the website cleared limited access. 

I came up with a solution did e2e tests for each step by manual test, inspecting to get element 'HTML' in page or sections, and writing down in coda.io before planning the test cases and developing whole e2e test scripts without running tests in Cypress Open by slowing down in each step with await in test scripts to decrease the website limited access when test running whole scripts.

Here, I moved all website element guides from coda.io in this project.  

**PDF Website Page Element Guide: Section**
* [Section: Page Header](https://awika-varathon.github.io/automationpractice/website-element-guide/automationpractice-Section-Header.pdf)
* [Section: Sidebar Category Page](https://awika-varathon.github.io/automationpractice/website-element-guide/automationpractice-Section-Sidebar_Category_Page.pdf)
* [Section: Product Detail (Card & Quick View & Full Detail)](https://awika-varathon.github.io/automationpractice/website-element-guide/automationpractice-Section-Product_Detail.pdf)

**PDF Website Page Element Guide: Page**
* [Page: Tab 'DRESSES'](https://awika-varathon.github.io/automationpractice/website-element-guide/automationpractice-Page-Tab_DRESSES.pdf)
* [Page: My Account](https://awika-varathon.github.io/automationpractice/website-element-guide/automationpractice-Page-My_Account.pdf)
* [Page: Authentication](https://awika-varathon.github.io/automationpractice/website-element-guide/automationpractice-Page-Authentication.pdf)
* [Page: Shopping Cart Summary](https://awika-varathon.github.io/automationpractice/website-element-guide/automationpractice-Page-Shopping_Cart_Summary.pdf)

**PDF Website Page Element Guide: Step**
* [Step: Proceed To Checkout](https://awika-varathon.github.io/automationpractice/website-element-guide/automationpractice-Step-Proceed_To_Checkout.pdf)

**PDF Website Page Element Guide: Filter**
* [Filter: Search](https://awika-varathon.github.io/automationpractice/website-element-guide/automationpractice-Filter-Search.pdf)
* [Filter: Sidebar Catalog](https://awika-varathon.github.io/automationpractice/website-element-guide/automationpractice-Filter-Sidebar_Catalog.pdf)

## Old & New Website Changes Guide

From [Project Progress](https://github.com/awika-varathon/automationpractice/wiki#project-progress), I re-coded test scripts to work on the new website with changes between the old website and the new website.

### Website's url 
<b>The old website: </b>[automationpractice.com](http://www.automationpractice.com/)<br>
<b>The new website: </b>[automationpractice.pl](https://www.automationpractice.pl/)<br><br>
**Solution:** 
* Changed baseURL in config to the new website's url.
* Fixed function in test scripts which refer website's url to the new website's url.

***

### Price text decimal 
<details>
<summary><b>The old website: </b>Shows all price texts with 2 decimals.</summary>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/94ad55b4-f861-49a6-861e-f8c1a8ef1cbe" alt="01-changes-old-01" width="800"/>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/c00b4f81-9613-4395-a592-4c29d5986922" alt="01-changes-old-02" width="800"/>
</details>

<details>
<summary><b>The new website: </b> Shows all price texts without decimals.</summary>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/82c26705-d0e0-44da-accc-dfe01246aba0" alt="01-changes-new-01" width="800"/>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/ae0688a3-a9ab-4560-9d43-87a080ccd4f5" alt="01-changes-new-02" width="800"/>
</details>

**Solution:** 
* Fixed function in test scripts to check and create price texts as decimals 0.
* Set all product prices in the golden data file `produce_detail_db` (.json and .xlsx) as decimals 0

***

###  Real-time events when doing action adding, deleting, and editing to a product.  
**About:** When doing action adding, deleting, and editing to a product, 'Cart' and 'Shopping Cart Summary' will show the result of the action of product detail and product total as real-time events.
<details>
<summary><b>The old website:</b> Works as real-time events.</summary>
</details>

<details>
<summary><b>The new website:</b> Realtime events do not work and in some cases return with a popup of an error message and have to reload the page to see the result of the action of product detail and product total.</summary>
<br><b>Add: See in 'Popup after adding a product'</b><br>
<br><b>Delete: Still, show all products in 'Cart' after click delete</b><br>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/fd331150-1168-4885-ac09-573a80bce788" alt="02-changes-new-01" width="800"/>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/38825b6d-8635-485b-b486-9fb0ca0f3c78" alt="02-changes-new-02" width="800"/>

<br><b>Edit: Still, show product detail and product total as before editing</b><br>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/585705a1-efd3-48c8-b82f-6887ac9b2ea6" alt="02-changes-new-03" width="800"/>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/8b87119a-4cb0-43bc-a934-fc24c58d3659" alt="02-changes-new-04" width="800"/>
</details>

**Solution:** 
*  If return with a popup of an error message, click on `body` to close the popup first then reload page or click 'Chect out' again to reload the result of the action before checking product detail and product total.

***
 
###  Popup after adding a product
**About:** When adding a product from card, quick view popup, and view product detail page by clicking 'Add To Cart' will show the popup 'Product successfully added to your shopping cart'.

<details>
<summary><b>The old website: </b>Shows the popup 'Product successfully added to your shopping cart' after adding a product to cart (realtime)</summary>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/c9271fe0-aa00-4352-9360-d404f0a75f77" alt="03-changes-old-01" width="800"/>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/9ea8c266-cc6f-47d8-b622-45d8aaa33ae9" alt="03-changes-old-02" width="800"/>
</details>

<details>
<summary><b>The new website: </b> Shows the popup of an error message. After refresh page, top of page shows error messages.</summary>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/935bbe99-5861-4a50-bece-a21b96b98f35" alt="03-changes-new-01" width="800"/>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/34f43fc8-c286-4907-a8b6-4fe72c391a15" alt="03-changes-new-02" width="800"/>
</details>

**Solution:** 
* Commented test scripts part checking detail and doing action in the popup. 
* Click on `body` to close the popup first then visit the homepage to reload adding the product to 'Cart' before checking product detail and product total.

***
 
###  Process to checkout: Shopping-cart summary
**About:** After clicking 'Check out' or 'Process to checkout', will to `Shopping-cart summary` page and do the process to checkout which has 6 steps
* Step 01. Summary
* Step 02. Sign in
* Step 03. Address
* Step 04. Shipping
* Step 05. Payment
* Step 06. Order Comfirmation

<details>
<summary><b>The old website:</b> Doing the process to checkout till Step 06. Order Confirmation. (See process in PDF Website Page Element Guide-Page: Shopping Cart Summary)</summary>
</details>

<details>
<summary><b>The new website: </b> Return error after clicking 'Process to checkout' button on Step 03. Address.</summary>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/a63d3fb9-618c-47c5-b346-c0fb84e0f41c" alt="04-changes-new-01" width="800"/>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/761b67ea-3353-4701-bf24-107bb4790651" alt="04-changes-new-02" width="800"/>
</details>

**Solution:** 
* Commented test scripts part Step 04. Shipping, Step 05. Payment, and Step 06. Order Comfirmation and stop test at checking Step 03. Address 

**Note:** When developed the test scripts on the old website, not sure whether the test scripts were developed till check the order reference's detail in my account's order history page successfully or not.

***
 
###  Step 03. Address
**About:** In Step 03. Address, when choosing a delivery address or unchecked 'Use the delivery address as the billing address.' and choosing a billing address 'YOUR DELIVERY ADDRESS' box and 'YOUR BILLING ADDRESS' box details are changed as real-time events.

<details>
<summary><b>The old website:</b> Works as real-time events.</summary>
</details>

<details>
<summary><b>The new website: </b>Works as real-time events but shows a popup of an error message after choosing dropdown or unchecked checkbox.</summary>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/a80cb85d-9f08-46b4-8a66-01480156bc27" alt="05-changes-new-01" width="800"/>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/68600263-a334-48f7-947d-2c5ac6ddbed3" alt="05-changes-new-02" width="800"/>
<img src="https://github.com/awika-varathon/automationpractice/assets/109526119/5b7da1dc-9aff-4a7c-9918-bc377bb1306e" alt="05-changes-new-03" width="800"/>
</details>

**Solution:** 
* Click on `body` to close the popup first after choosing dropdown or unchecked checkbox then doing whe next action or checking a delivery address and a billing address.
