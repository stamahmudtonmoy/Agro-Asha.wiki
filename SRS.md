# Chapter 1
## Introduction
The agriculture sector is vital for economies and food security. However, most farmers often encounter considerable hurdles in accessing prospective buyers and selling their produce effectively. In this modern digital era, there is an urgent need for an online platform that would bring together farmers and consumers directly by eliminating middlemen and allowing fair price determinations for both parties. With this in mind, the Farmer E-commerce Project seeks to address these by developing a comprehensive online marketplace for farmers. This will include showcasing farmers' products, communicating with buyers, and smoothing out the sales process to increase customer reach and profitability.

### 1.1 Purpose 
The Software Requirements Specification (SRS) aims to outline the requirements for developing an e-commerce platform tailored for the purchase of freshly cultivated vegetables. The platform's primary goal is to create an intuitive, user-friendly digital marketplace that connects affluent customers directly with regional vegetable growers and suppliers, ensuring access to premium-grade, organically grown vegetables. By emphasizing convenience, operational efficiency, and product quality, the platform intends to transform traditional vegetable purchasing methods, offering a seamless experience that promotes transparency, accessibility, and superior produce. Through a focus on quality, ease of use, and direct grower-to-consumer connections, the platform promises to revolutionize how vegetables are purchased and consumed, ensuring better access to fresh, organically grown produce for its users.

### 1.2 Intended Audience
Our target audience encompasses a broad spectrum of individuals across different demographics who seek convenience and reliability. They are interested in using our e-commerce platform to purchase fresh vegetables in a manner that seamlessly integrates with their lifestyle. Whether due to personal circumstances or the unpredictability of local stores, these individuals will soon turn to our platform to meet their dietary needs. This shift will be driven by several factors, including a deep appreciation for product quality, a natural inclination toward easy accessibility, and a preference for efficient user experiences. From those aiming to maintain a health-conscious diet within limited time constraints to those passionate about fine dining and the authenticity of ingredients, these consumers reflect the key audience for our platform. With a focus on optimizing time, ensuring quality, and simplifying the user experience, our platform presents a transformative solution that addresses a range of individual needs and aspirations.

### 1.3 Intended Use
The E-commerce platform, developed according to this Software Requirements Specification (SRS), is designed to act as a dynamic digital marketplace for buying fresh vegetables in a very fast and easy way by a wide range of customers. It has the following key features : 
* Smoothening Vegetables Purchase:
There will be a user-friendly interface that will allow customers to go through a variety of fresh vegetables that are up for sale, showing product information to make informed purchase decisions.
* Secure and Convenient Transactions:
It thus integrates secure payment gateways for seamless monetary transactions, the safety of sensitive user data, and confidentiality for any information that involves monetary transactions.
* Real-time Order Management:
It will also ensure that real-time updates on order status, confirmation, and tracking of delivery are availed to the users for end-to-end transparency and convenience in the buying process.
* Support and Interaction:
It aims to provide responsive customer support so that they can clear their inquiries, resolve all concerns, and get timely assistance with their orders and interactions on the platform.
* Bridging Farmers and Consumers:
The big vision for this platform is to directly connect buyers with local farmers and suppliers for fresh vegetables, provide transparency in the supply chain, and help the local agricultural community.
* Administrative Oversight:
This would, in turn, allow the administrators to manage the product catalog, process orders, and interact with customers for smooth operation and support.

The purpose of the website will be to create an avenue where customers can directly engage local agricultural producers for a wide variety of fresh vegetables in a secure, easy, and innovative manner. By improving the shopping experience, ensuring transaction safety, and having sensitive customer support, the website will ensure increased customer satisfaction and ease of procurement.

### 1.4 Product Scope
The scope of the proposed E-commerce platform, as established in this Software Requirements Specification (SRS), will include an exhaustive set of features and functionalities that will provide a dynamic and very user-friendly environment to both customers and administrators. The major modules of this online platform will include:
* User Registration and Authentication:
This will facilitate easy processing for user registration, account creation, profile management, and user authentication in an extremely secure manner.
* Browse and Search Functionality:
Users will be presented with an intuitive interface where they can browse a large variety of fresh vegetables by filtering and sorting options as they search.
* Product Details and Descriptions:
Each product listing includes detailed descriptions, high-quality images, and prices, allowing users to make better purchasing decisions.
* Shopping Cart and Checkout: 
The shopping cart feature in the platform will enable users to add and review items in their cart before checkout. At checkout, the user will be allowed to provide the payment and shipping information through secure means.
* Admin Dashboard and Management:
The administrators will have a personal dashboard through which they can administer the postings of products, quantities available in stock, order processing, and customer service interactions.
* Payment Gateway Integration:
The platform will provide secure payment gateways to ensure safe and efficient transactions by securing the financial data of users during the transaction process.
* Responsive Design:
The platform shall be designed with a responsive layout so that the user experience is preserved and the platform is easy to use on desktops, tablets, and smartphones.
* Data Security and Privacy:
A strong mechanism for data security will be implemented regarding user information, so that the confidentiality and security of data at all stages of interaction are strictly followed as per data protection laws.

In summary, the scope is to design an E-commerce platform for creating a comprehensive digital marketplace with particular emphasis on fresh vegetable purchases. It should provide a more user-oriented ecosystem, increase customer participation in the buying process, guarantee secure transactions, and facilitate ease in order management for both users and administrators.

### 1.5 Risk Definitions
Risks associated with this agriculture e-commerce project are those problems that might stand in the way of the success of the system. They are categorized below:
* Technical Risks:
These risks concern software development matters, hardware compatibility issues, and overall system performance. 
Examples:
        1.  Data Breach: Unauthorized access to sensitive customer or business data.
        2.  Integration Issues: Difficulties in integrating third-party services or APIs.
* Operational Risks:
These risks affect the day-to-day operations of the system and the user experience.
Examples:
        1.  Downtime: System outages or server failures leading to unavailability.
        2.  Scalability: Inability to accommodate increased user traffic as the platform grows.
* Market Risks:
Market risks arise from changes in customer preferences and from competitive forces.
Examples:
       1.  Changing demands: Rapid variations in consumption behavior and preference.
       2.  Competition: Increasing competition that affects market share and profitability.
* Regulatory Risks:
Regulatory risks involve compliance with legal standards and industry regulations.
Examples:
        1. Data Law Violation: Failure to comply with data protection laws, including GDPR.
        2.  Product Standards: Offering products that do not meet legal or industry standards.
* Financial Risks
These risks include financial challenges in budget management and external economic conditions. 
Examples:
        1.  Budget Overruns: Exceeding the allocated project budget.
        2.  Economic Instability: Fluctuations in economic conditions leading to reduced consumer spending.

All these risks should be covered in an all-inclusive Risk Management Plan to proactively minimize their impact and guarantee the success of the project. It will define strategies of risk mitigation, monitoring of potential problems, and adapting to emerging ones.

# Chapter 2
##  Overall Description
The Agriculture E-commerce Project is an online platform designed to connect farmers directly with consumers, eliminating intermediaries and enabling farmers to reach a wider audience. This platform will provide buyers with easy access to fresh, high-quality agricultural products and offer farmers the ability to showcase their products, manage their listings, and directly engage with customers. The platform's primary objective is to address the challenge farmers face in accessing larger markets while providing consumers with a seamless online experience for purchasing agricultural products. It includes essential features such as user registration, secure payment gateways, real-time order tracking, and responsive customer support. Administrators will have the tools to manage products, orders, and customer interactions efficiently.
It aims to create a transparent and efficient marketplace that supports local agriculture and fosters stronger connections between farmers and consumers.

### 2.1 User Classes and Characteristics:
The project aims to bridge the gap between farmers and consumers by creating a digital platform where farmers can directly sell their products. It empowers farmers with a user-friendly interface to add, manage, and showcase their products online, increasing their digital presence and market reach. Consumers, on the other hand, can directly browse and purchase products from farmers, fostering a transparent and direct connection between producer and buyer.
Key Features:

**FarmerRole**:
* Farmers can create accounts, add product listings, and manage their inventory.
* They can update product details, pricing, and availability in real-time.
* Access to customer feedback and order management to improve services.

**BuyerRole**:
* Buyers can create accounts, browse products listed by farmers, and purchase items directly.

**AdminRole**:
* Admins can manage user accounts (Farmers and Buyers).

### 2.2 User Needs
Farmers and sellers often face challenges in expanding their market reach beyond their local areas due to limited access, which can result in fewer sales opportunities and reduced profitability. This platform offers distinct advantages for both farmers and buyers. Farmers can utilize the site to display their products and tap into a broader customer base. By creating profiles, sharing images, detailed descriptions, and information about their farming methods, they can attract more customers and build a solid reputation for their high-quality goods. On the buyer's side, the platform simplifies the process of finding and connecting with local farmers. Users can search for specific items, compare prices, and read feedback from other customers, helping them make well-informed purchasing choices while supporting local growers. Additionally, features such as online ordering and delivery options add to the convenience, allowing buyers to access fresh produce directly from farmers with ease.
Overall, this platform provides a bridge between farmers and buyers, encouraging local agriculture and strengthening the sense of community.

### 2.3 Operating Environment
The operating environment for the Agriculture E-commerce platform is as follows :
* Operating System: Compatible with any kind of Operating System (OS) that supports web browsing.
* Database: MongoDB.
* Platform: JavaScript, utilizing the React Framework.

###  2.4 Constraints
Here are the Constraints of the Agriculture E-commerce platform :
*  User Adoption: Encouraging both farmers and buyers to adopt the platform will require targeted marketing efforts and a user-friendly interface.
*  Data Accuracy: Maintaining precise and reliable product information while preventing misleading content from farmers is critical to the platform’s credibility.
*  Privacy and Security: Protecting user data and ensuring secure transactions are essential to fostering trust in the platform.
*  Infrastructure: Consistent internet access and reliable devices are necessary for users to effectively engage with the platform.

### 2.5 Assumptions
* Users have access to devices (such as smartphones, tablets, or computers) that support internet browsing and are capable of interacting with the platform's web interface.
* Reliable internet access is available to both farmers and buyers, ensuring smooth use of the platform without interruptions.
* Users are familiar with basic web browsing and can navigate through a website, perform searches, and interact with online forms.
*  Farmers can provide accurate information about their products, including details like quality, farming methods, and pricing.
* Third-party services like secure payment gateways and delivery services are operational and available for seamless integration.
* Compliance with local regulations regarding e-commerce and agricultural sales is assumed to be upheld by the platform users.
* Farmers have the technological capability to upload images and product descriptions of their produce.

# Chapter 3
## Requirements
### 3.1 Functional Requirements
1. Registration and Login

**User Story**:
As a new user, I want to register and log in so that I can use the platform’s features.

**Confirmation**:
* Success – valid user logged in and redirected to home page.
* “Remember me” ticked – store cookie/automatic login next time.
* “Remember me” not ticked – require manual login next time.

**Failure – display message**:
* “Email address in wrong format.”
* “Incorrect user name, please try again.”
* “Incorrect password, please try again.”
* “Service unavailable – please try again later.”
* “Account has expired – refer to account renewal page.”

2. Forget Password

**User Story**:
As a user, I want to recover my password if I forget it so that I can regain access to my account.

**Confirmation**:
* Success – reset email/link sent to user’s email.

**Failure – display message**:
* “Email not found in system.”
* “Invalid email format.”
* “Reset link expired – request a new one.”

3. Cart and User Profile

**User Story**:
As a user, I want to view and manage my cart and profile so that I can edit my information and complete purchases.

**Confirmation**:
* Success – cart and profile pages load with current data.

**Failure – display message**:
* “Profile update failed – check required fields.”
* “Unable to retrieve cart – please try again.”

4. Adding Products

**User Story**:
As a farmer, I want to add new products with images and descriptions so that I can offer them for sale.

**Confirmation**:
* Success – product is saved and listed in the marketplace.

**Failure – display message**:
* “All fields are required.”
* “Image upload failed – please try again.”
* “Price must be a valid number.”
* “Service unavailable – please try again later.”

5. Update and Delete Product

**User Story**:
As a farmer, I want to edit or remove my product listings so that I can keep my shop up to date.

**Confirmation**:
* Update Success – changes saved and visible.
* Delete Success – product removed from the marketplace.

**Failure – display message**:
* “You are not authorized to edit/delete this product.”
* “Update failed – please check input fields.”
* “Delete failed – please try again later.” 

6. Search Products

**User Story**:
As a buyer, I want to search for products using keywords so that I can find what I’m looking for quickly.

**Confirmation**:
* Success – matching results are displayed.

**Failure – display message**:
* “No products match your search.”
* “Search error – please try again.” 

7. Filter By Price

**User Story**:
As a buyer, I want to filter products by price range so that I can see only items that fit my budget.

**Confirmation**:
* Success – only products within the selected price range are displayed.

**Failure – display message**:
* “No products found in this price range.”
* “Invalid price input – please enter numeric values.”

8. Filter By Category

**User Story**:
As a buyer, I want to filter products by category so that I can quickly find specific types of items.

**Confirmation**:
* Success – only products from the selected category are shown.

**Failure – display message**:
* “No products found under this category.”
* “Category does not exist – please try again later.”

9. Payment Gateway Integration

**User Story**:
As a customer, I want to pay securely through a trusted gateway so that I can complete purchases safely.

**Confirmation**:
* Success – payment processed and order confirmed.

**Failure – display message**:
* “Payment failed – please check your details.”
* “Payment gateway timeout – try again.”
* “Insufficient funds or card declined.” 

10. Context and Logout

**User Story**:
As a logged-in user, I want to see contextually relevant information (name, role) and be able to log out securely.

**Confirmation**:
* Success – user name and role shown; logout button visible and functional.

**Logout**:
* Success – session ends, user is redirected to the login page.
* Failure – display message: “Logout failed – please try again.”

###  3.2 Non-Functional Requirements
#### 3.2.1 Performance
* The platform must efficiently manage simultaneous user interactions and transactions.
* Product listings and search results should load quickly to ensure a smooth user experience.
#### 3.2.2 Security
* User data, including personal and payment information, must be securely stored and transmitted.
* Secure authentication protocols should be implemented to protect user accounts.
#### 3.2.3 Usability
* The user interface should be intuitive and user-friendly for both farmers and buyers.
* The platform must be compatible across different devices, including smartphones and desktops.






