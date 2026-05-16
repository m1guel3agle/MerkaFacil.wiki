<details>
<summary><strong>Deliverable 1: Project definition and Software Requirements Specification</strong></summary>

# Deliverable 1 - Merkafacil (Project definition and Software Requirements Specification)
## 1. Introduction
### 1.1 Product perspective

Merkafacil is a lightweight web-based e-commerce application designed to support neighborhood stores in organizing their sales processes and managing product stock digitally. The system aims to reduce operational overload by allowing customers to place orders online while administrators manage products, prices, and incoming orders efficiently.

* The application will be developed using Django and Python as the backend framework
* SQLite as the database engine
* HTML/CSS for the user interface. 
* The system will operate as a web platform accessible through modern browsers.
* External services (future) OpenAI (ChatGPT) for chatbot or modern recommendations.

### 1.2 Product funtions

* Display digital product catalog.

* Show real-time product availability.

* Register / log-in users.

* Create shopping cart.

* Add or remove products from shopping cart.

* Place orders.

* Choose payment method (cash / credit card).

* Show store status (Open / Closed).

* View incoming orders (administrator / cashier).

* Create and manage products (administrator).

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
| FR2  | IF a user creates an account THEN THE Merkafacil system SHOULD store the their username | Should |
| FR3  | WHILE the user is browsing the digital store catalog THE Merkafacil system SHALL PROVIDE the user WITH THE ABILITY TO watch in real-time product availability information | Must |
| FR4  | IF the store has the delivery option THEN THE Merkafacil system SHOULD PROVIDE the user WITH THE ABILITY TO choose BETWEEN store pickup AND delivery | Should |
| FR5  | IF the store has different payment options THEN THE Merkafacil system SHOULD PROVIDE the user WITH THE ABILITY TO choose BETWEEN cash AND credit card | Should |
| FR6  | THE Merkafacil system COULD provide the user with a digital receipt | Could |
| FR7  | WHILE the user waits for the order THE Merkafacil system SHOULD give the order status| Should |
| FR8  | THE Merkafacil system SHALL PROVIDE the user WITH THE ABILITY TO log into the system using valid credentials | Should |
| FR9  | THE Merkafacil system SHALL PROVIDE the user WITH THE ABILITY TO create a new account by providing required personal information such as name, email, and password | Should |
| FR10 | IF new orders are placed in the digital store THEN THE Merkafacil system SHALL allow the cashier to view incoming orders | Must |
| FR11 | THE Merkafacil system SHALL PROVIDE the user WITH THE ABILITY TO securely log out of the system, terminating the current session | Should |
| FR12 | THE Merkafacil system SHOULD PROVIDE the client WITH THE ABILITY TO request delivery within 2 minutes | Should |
| FR13 | THE Merkafacil system SHALL PROVIDE the administrator WITH THE ABILITY TO edit product prices | Must |
| FR14 | THE Merkafacil system SHALL PROVIDE the user WITH THE ABILITY TO request an order to the store | Must |
| FR15 | THE Merkafacil system SHALL PROVIDE the administrator WITH THE ABILITY TO create a new product  | Must |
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

## 3. Video

https://youtu.be/Yp9dk1rSh_I?feature=shared

</details>

<details>
<summary><strong>Deliverable 2: Solution design + Functionality preview</strong></summary>

## 1. Architecture & Data

### 1.1 Deployment Diagram
<img width="1097" height="479" alt="image" src="https://github.com/user-attachments/assets/9205af19-6197-4808-9189-6b3637b17368" />


Brief description.

* Users on PC access the app via HTTP.
* The Django project runs on a Linux VM (GCP).
* OS tools: Python, pip, git.
* Project deps from requirements.txt: Django, Stripe, matplotlib.
* Apps: productos, carrito, core.
* DB: SQLite3.
* External over HTTP: Bootstrap (UI) and Whatsapp (API).

### 1.2 Component Diagram
<img width="860" height="571" alt="image" src="https://github.com/user-attachments/assets/12bdcb54-ba57-487d-b4c6-fd1d957dddb5" />

Requirements FR2, FR3, FR4, FR5, FR10, FR12, FR13, FR15, FR16, FR20, FR21, FR22, and FR23 are not included in the component diagram because they are not directly represented by functions in any views.py file. Some of them belong to persistence or model-level logic, some are related to admin or configuration behavior, and others are planned or partially implemented features that are not exposed through a dedicated view function.

### 1.3 Data Model
<img width="905" height="643" alt="image" src="https://github.com/user-attachments/assets/9f617d4d-e32b-4bf9-a9c7-f45609a39a5e" />

This data model represents the main entities of the MerkaFacil system. User stores customer account information, Product represents the items available in the catalog, and StoreConfig keeps the store status, such as whether it is open or closed.

Order stores each purchase made by a user, while OrderItem contains the individual products included in that order. In this way, one user can have many orders, and one order can contain many order items, which allows the system to keep the purchase history and the details of each requested product.

## 2. Mockups
### Carrito de compras

<img width="800" height="600" alt="1 png" src="https://github.com/user-attachments/assets/a7f8d77b-7031-4a15-b32e-6416d32a82a9" />

### Pedidos

<img width="800" height="600" alt="2 png" src="https://github.com/user-attachments/assets/7fa7c9cc-bbca-4b11-aea6-17afa21c10a8" />

### Home

<img width="800" height="600" alt="3 png" src="https://github.com/user-attachments/assets/30fb449f-60da-4544-bcde-b6ca54c7b9ba" />

**Views:**
- home
- carrito de compras
- pedidos

## 3. Repository 

**Links:**
- Repo: https://github.com/m1guel3agle/MerkaFacil

**Branch:**
- default branch: main.

## 4. Video

[Video](url) https://www.youtube.com/watch?v=r373aXvDCMc

## 5. Project Management 

[--](url) https://github.com/m1guel3agle/MerkaFacil/wiki/Weeklies

</details>

<details>
<summary><strong>Deliverable 3: MPV</strong></summary>

# Deliverable 3 - MVP
### 1. Architecture & Data
### 1.1 Deployment Diagram
<img width="1335" height="625" alt="image" src="https://github.com/user-attachments/assets/4525dd20-6086-4cb7-9991-08eeba363aa6" />

The only modification made to the deployment diagram was the standardization of class and file names into English. Furthermore, two new classes were added: OrderItem, responsible for representing the individual products within an order, and StoreConfig, which handles the store’s status, including whether it is open or closed.

Brief description.

* Users on PC access the app via HTTP.
* The Django project runs on a Linux VM (GCP).
* OS tools: Python, pip, git.
* Project deps from requirements.txt: Django, Stripe, matplotlib.
* Apps: productos, carrito, core.
* DB: SQLite3.
* External over HTTP: Bootstrap (UI) and Whatsapp (API).

### 1.2 Component Diagram 
<img width="860" height="571" alt="image" src="https://github.com/user-attachments/assets/efbbf2e3-ac24-4ed8-9392-3a926787cb4a" />

In the component diagram, all functions previously defined in each application's views.py have now been implemented. Dependencies between components are represented using dashed lines. Furthermore, we included the requirements that were missing in Delivery 2, as well as those developed during Sprint 3.

Requirements FR2, FR3, FR4, FR5, FR10, FR12, FR13, FR15, FR16, FR20, FR21, FR22, and FR23 are not included in the component diagram because they are not directly represented by functions in any views.py file. Some of them belong to persistence or model-level logic, some are related to admin or configuration behavior, and others are planned or partially implemented features that are not exposed through a dedicated view function.

### 1.3 Data Model
<img width="905" height="643" alt="image" src="https://github.com/user-attachments/assets/12fa57e6-ba98-46ec-91ae-4de2f18b030f" />

In the data model, all database tables available in the /admin interface are now fully represented. The tables, which were previously named in Spanish, have been standardized to English—namely Products, User, and Order—and two additional tables, OrderItem and StoreConfig, have been added.

This data model represents the main entities of the MerkaFacil system. User stores customer account information, Product represents the items available in the catalog, and StoreConfig keeps the store status, such as whether it is open or closed.

Order stores each purchase made by a user, while OrderItem contains the individual products included in that order. In this way, one user can have many orders, and one order can contain many order items, which allows the system to keep the purchase history and the details of each requested product.

### 2. Corporate Image

<img width="1600" height="767" alt="image" src="https://github.com/user-attachments/assets/509a09ec-e40a-4ef4-9af3-5b45a2b2222f" />
<img width="1600" height="764" alt="image" src="https://github.com/user-attachments/assets/c0bdb375-540d-43c2-8d13-6482416a90ce" />
<img width="1600" height="767" alt="image" src="https://github.com/user-attachments/assets/3e2b975c-11e4-4aca-a7a1-dbec576bcc2e" />
<img width="1600" height="767" alt="image" src="https://github.com/user-attachments/assets/3816783b-fbec-4ef4-881a-4a3d1c8f48fe" />
<img width="1600" height="765" alt="image" src="https://github.com/user-attachments/assets/bb3dac98-ce74-4e88-ba1c-fef955e36032" />

### Logo and Slogan
<img width="693" height="573" alt="image" src="https://github.com/user-attachments/assets/da01f292-46b5-437c-bcbd-e74497cc0804" />

* Name: MerkaFácil
* Slogan: Del Barrio Pa' Tu Casa
* Color Palette: 
<img width="318" height="171" alt="image" src="https://github.com/user-attachments/assets/26c8c321-fa3b-45e5-b5ff-870deafdd445" />


## 3. Repository
What we updated for MVP:
* Commits from both members with clear messages (features, fixes, docs).
* requirements.txt includes baseline libs needed to run locally: Django 5, Pillow 
* README.md has quick start (venv, install, migrate, run) and project structure.

Run instructions (from README): clone → create venv → pip install -r requirements.txt → python manage.py migrate → python manage.py runserver → open http://127.0.0.1:8000/.

## 4. Video
[Video](url) https://www.youtube.com/watch?v=UTUnXuwwPYo
## 5. Project Management 

## Retrospective

* Continue: Expand the database by adding more products and enhance the orders and order management processes to improve overall system functionality.
* Start: Develop a category-based product filtering system, allow users to submit product reviews, and enhance product detail pages by including comprehensive specifications for each item.
* Stop: The user interface and overall front-end have been optimized for usability and intuitiveness, with the goal of providing a seamless user experience and preventing users from getting lost within extensive content.

</details>
<details>
<summary><strong>Deliverable 4: PMV + Documentation</strong></summary>

# Deliverable 4 - PMV + Documentation

## 1. Project requirements

| Identifier | Requirement Description | Developed (Yes / No) | Sprint |
|------------|--------------------------|-----------------------|--------|
| FR1 | THE Merkafacil system SHALL PROVIDE the user WITH THE ABILITY TO display a digital catalog within 1 second | Yes | 1 |
| FR2 | IF a user creates an account THEN THE Merkafacil system SHOULD store the their username | Yes | 1 |
| FR3 | WHILE the user is browsing the digital store catalog THE Merkafacil system SHALL PROVIDE the user WITH THE ABILITY TO watch in real-time product availability information | Yes | 1 |
| FR4 | IF the store has the delivery option THEN THE Merkafacil system SHOULD PROVIDE the user WITH THE ABILITY TO choose BETWEEN store pickup AND delivery | Yes | 3 |
| FR5 | IF the store has different payment options THEN THE Merkafacil system SHOULD PROVIDE the user WITH THE ABILITY TO choose BETWEEN cash AND credit card | Yes | 3 |
| FR6 | THE Merkafacil system COULD provide the user with a digital receipt | Yes | 2 |
| FR7 | WHILE the user waits for the order THE Merkafacil system SHOULD give the order status | Yes | 3 |
| FR8 | THE Merkafacil system SHALL PROVIDE the user WITH THE ABILITY TO log into the system using valid credentials | Yes | 2 |
| FR9 | THE Merkafacil system SHALL PROVIDE the user WITH THE ABILITY TO create a new account by providing required personal information such as name, email, and password | Yes | 2 |
| FR10 | IF new orders are placed in the digital store THEN THE Merkafacil system SHALL allow the cashier to view incoming orders | Yes | 2 |
| FR11 | THE Merkafacil system SHALL PROVIDE the user WITH THE ABILITY TO securely log out of the system, terminating the current session | Yes | 2 |
| FR12 | THE Merkafacil system SHOULD PROVIDE the client WITH THE ABILITY TO request delivery within 2 minutes | Yes | 1 |
| FR13 | THE Merkafacil system SHALL PROVIDE the administrator WITH THE ABILITY TO edit product prices | Yes | 1 |
| FR14 | THE Merkafacil system SHALL PROVIDE the user WITH THE ABILITY TO request an order to the store | Yes | 2 |
| FR15 | THE Merkafacil system SHALL PROVIDE the administrator WITH THE ABILITY TO create a new product | Yes | 1 |
| FR16 | THE Merkafacil system SHALL connect the database of the store | Yes | 1 |
| FR17 | THE Merkafacil system SHALL PROVIDE the users WITH THE ABILITY TO create a shopping cart | Yes | 2 |
| FR18 | THE Merkafacil system SHALL PROVIDE the users WITH THE ABILITY TO add products from the shopping cart | Yes | 2 |
| FR19 | THE Merkafacil system SHALL PROVIDE the users WITH THE ABILITY TO delete products from the shopping cart | Yes | 2 |
| FR20 | THE Merkafacil system SHALL see if the product is enabled at that moment | Yes | 2 |
| FR21 | THE Merkafacil system SHALL show the state of the store (Open or Closed) | Yes | 2 |
| FR22 | IF the user no longer wants the order THEN THE Merkafacil system COULD cancel the order IF AND ONLY IF less than 2 minutes have passed | Yes | 3 |
| FR23 | THE Merkafacil system COULD show a description of each product | Yes | 4 |
| FR24 | THE Merkafacil system SHOULD PROVIDE a visually improved home page with a clean, organized, and user-friendly interface | Yes | 3 |
| FR25 | The Merkafacil system should have an about page, where it tell information about the working group | Yes | 3 |
| FR26 | IF the user chooses to clear the shopping cart THEN THE Merkafacil system SHALL remove all products from the cart in a single action | Yes | 3 |
| FR27 | IF the user removes a single unit of a product from the cart THEN THE Merkafacil system SHALL update the product quantity accordingly without removing the entire product entry | Yes | 3 |
| FR28 | WHEN the user interacts with the system (e.g., adds or removes products from the cart) THEN THE Merkafacil system SHALL PROVIDE real-time feedback messages indicating the status of the action | Yes | 2 |
| FR29 | IF the user is an admin THEN THE Merkafacil system SHOULD PROVIDE the admin WITH THE ABILITY TO access to admin directly from home | Yes | 4 |
| FR30 | The MerkaFácil system COULD add a product to the user's favorites. | Yes | 4 |

## 2. System Design

## 2.1 Deployment Diagram
<img width="1302" height="620" alt="image" src="https://github.com/user-attachments/assets/38f572fd-c91e-4057-8c30-692337a3c3c9" />

The deployment diagram was updated to reflect the current architecture of the project. The main changes include: the server is now hosted on AWS instead of GCP, and access is available from both PC and Mobile devices (Windows/MacOS and Android/iOS). The diagram also corrects the app names to English (products, cart, core) and the database now includes five entities: User, Order, Product, OrderItem, and StoreConfig.

Brief description:

* Users on PC (Windows/MacOS) and Mobile (Android/iOS) access the app via HTTP through their browser.
* The Django project runs on a Linux execution environment hosted on an AWS Server.
* OS tools installed: Python (language), pip (package manager), and git (version control system).
* Project dependencies installed from requirements.txt: Django (framework), Pillow, tzdata, asgiref, sqlparse, and django-jazzmin (libraries).
* Apps: products, cart, core.
* DB: SQLite3, with entities: User, Order, Product, OrderItem, and StoreConfig.
1. External connection over HTTP: Bootstrap Server (UI styling).

## 2.2 Component diagram
<img width="1008" height="661" alt="image" src="https://github.com/user-attachments/assets/d7545aac-6fb4-4a21-b10a-fb3cc9f1b040" />

In the component diagram, all functions previously defined in each application's views.py have now been implemented. Dependencies between components are represented using dashed lines. Furthermore, we included the requirements that were missing in Delivery 2, as well as those developed during Sprint 3.

Requirements FR2, FR3, FR4, FR5, FR10, FR12, FR13, FR15, FR16, FR20, FR21, FR22, and FR23 are not included in the component diagram because they are not directly represented by functions in any views.py file. Some of them belong to persistence or model-level logic, some are related to admin or configuration behavior, and others are planned or partially implemented features that are not exposed through a dedicated view function.

## 2.3 Data model
<img width="918" height="658" alt="image" src="https://github.com/user-attachments/assets/1ed36909-1834-4b3e-996d-d261a9119d7a" />

## 3 Usability analisis

# Observaciones de Usabilidad del Sistema

## Observaciones de Clientes

| Aspecto Evaluado | Observación | Impacto | Acción de Mejora |
|---|---|---|---|
| Login y Registro | Se evidencia un fácil uso del sistema de login y registro. | Positivo | Mantener la estructura actual del proceso de autenticación y conservar la simplicidad de la interfaz. |
| Vista de Productos | Se evidencia un uso fácil e intuitivo de la vista de productos. | Positivo | Optimizar el diseño visual y agregar filtros o categorías para mejorar aún más la experiencia del usuario. |
| Gestión de Órdenes | Se evidencia un fácil manejo de órdenes, elección de tipo de pago y tipo de entrega. | Positivo | Implementar mensajes de confirmación y seguimiento de pedidos para mejorar la claridad del proceso. |

---

## Observaciones de Administradores

| Aspecto Evaluado | Observación | Impacto | Acción de Mejora |
|---|---|---|---|
| Registro y Login | Se evidencia un uso intuitivo para registrarse y logearse. | Positivo | Mantener la estructura actual y reforzar medidas de seguridad en autenticación. |
| Panel Administrativo | Se evidencia que el usuario administrador presenta problemas al momento de entender las tablas dentro del panel administrativo. | Negativo | Rediseñar las tablas utilizando nombres más descriptivos, colores diferenciadores y mejor organización visual. |
| Gestión de Productos | Se evidenció un buen manejo de la base de datos de los productos. | Positivo | Continuar optimizando la administración de productos y agregar validaciones automáticas para evitar errores de ingreso. |
| Gestión de Órdenes | Se evidenció un uso intuitivo para visualizar las órdenes recibidas, aunque existe cierta confusión respecto al estado de estas. | Moderado | Implementar etiquetas visuales, colores o íconos para diferenciar claramente los estados de las órdenes. |

## 4. Repository 
[Repository](https://github.com/m1guel3agle/MerkaFacil)

## 5. Video 

## 6. Project Management 
## Retrospective

* Continue: Expand the database by adding more products and enhance the orders and order management processes to improve overall system functionality.
* Start: Develop a category-based product filtering system, allow users to submit product reviews, and enhance product detail pages by including comprehensive specifications for each item.
* Stop: The user interface and overall front-end have been optimized for usability and intuitiveness, with the goal of providing a seamless user experience and preventing users from getting lost within extensive content.

</details>