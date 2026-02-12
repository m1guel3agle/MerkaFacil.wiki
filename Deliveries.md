<details>
<summary><strong>Deliverable 1: Project definition and Software Requirements Specification</strong></summary>

# Deliverable 1 - Merkafacil (Project definition and Software Requirements Specification)
## 1. Introduction
### 1.1 Product perspective

Merkafacil is a lightweight web-based e-commerce application designed to support neighborhood stores in organizing their sales processes and managing product stock digitally. The system aims to reduce operational overload by allowing customers to place orders online while administrators manage products, prices, and incoming orders efficiently.

The application will be developed using Django (Python) as the backend framework, SQLite as the database engine, and HTML/CSS for the user interface. The system will operate as a web platform accessible through modern browsers.

The platform will be used by two main types of users:

Administrative users: store owners, cashiers, and delivery personnel who manage products, orders, and store information.

Customers: individuals who browse the digital catalog, check product availability, create a shopping cart, and place orders.

Since many store administrators may have limited technical knowledge, the system will prioritize simple and user-friendly interfaces. Customers are expected to have basic familiarity with websites or mobile applications.

The system operates under the following constraints:

Requires internet connection (Wi-Fi).

Supports approximately up to 30 concurrent users.

Depends on external payment gateway APIs for electronic payments.

Must comply with data protection and e-commerce regulations.

Uses SQLite as a lightweight database solution for small-scale stores.

### 1.2 Product funtions

* Display a digital product catalog with real-time stock availability.

* Allow users to register, log in, and store personal information.

* Enable customers to create and manage a shopping cart.

* Allow customers to place orders and select payment methods (cash or credit card).

* Show store status (Open or Closed).

* Provide order status tracking (Paid, Ready for pickup, On the way, Completed).

* Allow administrators to create, edit, and manage products.

* Enable administrators to edit product prices and stock.

* Allow cashiers to view incoming orders and update their status.

* Provide optional features such as digital receipts, order cancellation (within time limit), and product reviews.


### 1.3 User characteristics

The users who will use the application range from administrators to customers. The administrative sector is made up of those individuals who manage the information and keep it in constant flow, for example the store owner, the cashier, or the delivery person. On the other hand, the customer is anyone who consumes the store’s products.

In many cases, the owners or the people in charge of the store usually have an intermediate or very basic level of technical knowledge, or in some cases they do not have much previous experience using digital systems. For this reason, our platform is designed to be easy to use, since we will use very friendly interfaces.

Customers, on the other hand, may have a higher level of knowledge, since it is expected that many young people will interact with the platform, especially those who do not find it very appealing to go to a store and choose products in person. At the very least, they are expected to be familiar with the basic use of websites and mobile apps. These users will use the system to view the store status, see the available products, and create a shopping cart that stores the selected items.

### 1.4 Limitations

- **Hardware limitations:** Not all stores have equipment that meets current requirements to ensure the performance of the application. In addition, the Wi-Fi network may not be very stable, which can affect the arrival of orders.

- **Parallel operations:** The system must support multiple users using the platform at the same time. However, since we are talking about a small store, the estimated capacity of concurrent users on the platform is around 30 customers.

- **Regulatory policies:** The system must comply with applicable laws related to electronic commerce, data protection, and user privacy.

- **Security and protection:** Basic security measures must be implemented to protect the information of users and stores, including databases. However, this may be limited due to the scope of the project.

- **System adaptation:** Administrative users are already used to carrying out their processes in a certain way, so changing their way of working completely may be an inconvenient process at the beginning.

## 2.Specific requirements
### 2.1 Functional Requirements

| ID   | Requirement | Priority |
|------|------------|----------|
| FR1  | THE Merkafacil system SHALL PROVIDE the user WITH THE ABILITY TO display a digital catalog within 1 second | Must |
| FR2  | IF a user creates or accesses an account THEN THE Merkafacil system SHOULD store the purchase history | Should |
| FR3  | WHILE the user is browsing the digital store catalog THE Merkafacil system SHALL PROVIDE the user WITH THE ABILITY TO watch real-time product availability information | Must |
| FR4  | IF the store has the delivery option THEN THE Merkafacil system SHOULD PROVIDE the user WITH THE ABILITY TO choose BETWEEN store pickup AND delivery | Should |
| FR5  | IF the store has different payment options THEN THE Merkafacil system SHOULD PROVIDE the user WITH THE ABILITY TO choose BETWEEN cash AND credit card | Should |
| FR6  | THE Merkafacil system COULD provide the user with a digital receipt | Could |
| FR7  | WHILE the user waits for the order THE Merkafacil system SHOULD provide the order status (Paid, Ready for pickup, On the way) | Should |
| FR8  | IF a user creates or accesses an account THEN THE Merkafacil system SHOULD store user information (address, username, phone number) | Should |
| FR9  | THE Merkafacil system SHOULD allow editing the database as a developer | Should |
| FR10 | IF new orders are placed in the digital store THEN THE Merkafacil system SHALL allow the cashier to view incoming orders | Must |
| FR11 | IF the order is already done THEN THE Merkafacil system SHOULD allow the cashier to change the status of the order | Should |
| FR12 | THE Merkafacil system SHOULD provide the client WITH THE ABILITY TO request delivery within 2 minutes | Should |
| FR13 | THE Merkafacil system SHALL PROVIDE the administrator WITH THE ABILITY TO edit product prices | Must |
| FR14 | THE Merkafacil system SHALL PROVIDE the user WITH THE ABILITY TO request an order to the store | Must |
| FR15 | THE Merkafacil system SHALL PROVIDE the administrator WITH THE ABILITY TO create products and display them in the digital store | Must |
| FR16 | THE Merkafacil system SHALL connect the database of the store | Must |
| FR17 | THE Merkafacil system SHALL PROVIDE the users WITH THE ABILITY TO create a shopping cart | Must |
| FR18 | THE Merkafacil system SHALL PROVIDE the users WITH THE ABILITY TO add products from the shopping cart | Must |
| FR19 | THE Merkafacil system SHALL PROVIDE the users WITH THE ABILITY TO delete products from the shopping cart | Must |
| FR20 | THE Merkafacil system SHALL see if the product is enabled at that moment | Must |
| FR21 | THE Merkafacil system SHALL show the state of the store (Open or Closed) | Must |
| FR22 | IF the user no longer wants the order THEN THE Merkafacil system COULD cancel the order IF AND ONLY IF less than 2 minutes have passed | Could |
| FR23 | THE Merkafacil system COULD allow adding a product review | Could |

### 2.2 Usability requirements

| ID  | Requirement |
|-----|------------|
| UR1 | At least 90% of first-time users shall be able to successfully place an order (product selection, cart, and confirmation) without external assistance. |
| UR2 | A registered user shall be able to complete a standard purchase in 2 minutes or less under normal network conditions. |
| UR3 | The system shall maintain a user error recovery rate of at least 90% (users can correct mistakes without abandoning the order). |
| UR4 | The checkout process shall require no more than 5 user interactions to complete payment selection and order confirmation. |
| UR5 | At least 85% of users shall rate the application as “easy to use” or higher in post-use usability evaluations. |

### 2.3 Logical database requirements

| ID      | Requirement |
|---------|------------|
| LDR-01  | A User shall have id (PK), username (max_length=50, unique), password (encrypted), phone_number (max_length=15), and address (max_length=150). |
| LDR-02  | A Product shall have id (PK), name (max_length=100), description (max_length=250), price (decimal > 0), stock_quantity (integer ≥ 0), and availability_status (Available / Out_of_Stock). |
| LDR-03  | An Order shall have id (PK), user_id (FK → User), order_date (timestamp), status (Pending, Paid, Ready_for_Pickup, On_the_Way, Completed, Cancelled), and total_amount (decimal ≥ 0). |
| LDR-04  | An OrderDetail shall store id (PK), order_id (FK → Order), product_id (FK → Product), quantity (integer > 0), and subtotal (decimal ≥ 0). |
| LDR-05  |  Stock quantity shall not allow negative values; database-level constraint required. |


### 2.4 restrictions
The system will be subject to several conditions to ensure its proper operation:

- **Internet connectivity:** The system must have an active internet connection, since it is an application that needs to communicate online and may depend on other APIs. For this reason, the minimum requirement for its operation is a computer with a Wi-Fi connection.

- **User capacity:** The system cannot handle a large number of users at the same time, so there is a restriction on the number of people who can be connected simultaneously or stored in the database. Exceeding this limit may generate conflicts in the application and may even cause the system to crash.

- **Payment gateway dependency:** Since this is an e-commerce type system, it will use a payment gateway implemented through APIs. Any issue that occurs in an electronic payment cannot be fully controlled by the system, as it depends on external services.

- **System maintenance:** The maintenance of the system is limited, since it will be developed only by the students of the group, without support from an external team, which restricts the complexity of the solution that can be implemented.

</details>
