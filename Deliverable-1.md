# Introduction

--- 

## 1.1 Purpose

EAFIT TRADE is a platform designed to facilitate the buying and selling of products within the university community. Our software enables users (both buyers and sellers) to efficiently post, search, and rate products, promoting local commerce within EAFIT University.

## 1.2 Scope

EAFIT TRADE will provide a digital tool where users can:

- Create a profile as a buyer or seller.
- Post products with images, descriptions, and prices.
- Search and filter available products.
- Leave reviews and ratings on products and sellers.
- Interact with AI (via the Gemini API) to receive product recommendations and platform assistance.

The system will be available as a web application, developed with Django for the backend and React for the frontend, using SQLite as the default database.

## 1.3 Product Overview

### 1.3.1 Product Perspective

EAFIT TRADE will be a standalone system designed specifically for the university community. While it will function independently in this initial phase, future versions may explore integration with internal university systems for user validation.

The platform will incorporate the following technologies:

- **Backend:** Django with Django REST Framework.
- **Database:** SQLite.
- **Frontend:** React with Tailwind CSS.
- **AI API:** Gemini for support and product recommendations.

### 1.3.2 Product Functions

EAFIT TRADE creates an efficient and secure marketplace within the university environment. Users can confidently engage in transactions, explore AI-driven recommendations, and provide feedback through a structured review system. The platform fosters a sense of community by enabling seamless interactions between buyers and sellers.

### 1.3.3 User Characteristics

The product is intended for students, professors, and employees of EAFIT University who wish to sell or buy products within the community. A basic level of technological proficiency is assumed, so the platform will prioritize usability and an intuitive interface.

### 1.3.4 Limitations

- **Verification System:** Initially, user verification will be limited to email authentication.
- **Payment Integration:** Transactions will need to be completed outside the platform as no payment gateway is integrated in this phase.
- **User Support:** Customer support will be limited to a knowledge base and community-driven assistance until further iterations.

## 1.4 Definitions

- **API:** Application Programming Interface that enables communication between services.
- **Database:** System for storing user, product, and transaction data.
- **Gemini AI:** Google's artificial intelligence used to provide recommendations within the platform.
- **SQLite:** Lightweight database used in Django's backend.

---

# 2. References

The project's costs at this stage are mainly limited to the use of the Gemini API, with pricing varying based on request volume:  
🔗 [Gemini API Pricing](https://ai.google.dev/pricing)

Technologies used include:

- **Django:** [Django Documentation](https://docs.djangoproject.com/en/5.0/)
- **Django REST Framework:** [DRF Documentation](https://www.django-rest-framework.org)
- **React:** [React Documentation](https://react.dev/)
- **Tailwind CSS:** [Tailwind CSS Documentation](https://tailwindcss.com/docs/installation)

The team plans to gather feedback from students and potential users to improve the platform in future iterations.

---

# **3. Specific Requirements**  

## **3.1 External Interfaces**  

**EAFIT TRADE** integrará **Google’s Gemini AI** para ofrecer recomendaciones personalizadas y asistencia en la plataforma. Basado en el comportamiento de búsqueda e historial de interacciones, el sistema generará sugerencias relevantes y adaptadas a cada usuario. La comunicación con la API se realizará mediante métodos RESTful (GET, POST) en formato JSON, con respuestas en menos de 2 segundos para garantizar una experiencia fluida.  

### **GEMINI API**  
🔗 [Gemini API Documentation](https://ai.google.dev/pricing)  

## 3.2 Functions  
 
| UID  | Requirement Description |
|------|-------------------------|
| FN01 | The system shall provide the user with the ability to create a profile and view it. |
| FN02 | The system shall provide the user with the ability to edit their profile and see the changes. |
| FN03 | The system shall allow the user to add a product with its description, price, and photo, and it shall be visible in their profile. |
| FN04 | The system shall allow the user to edit a product and see the changes in the product description. |
| FN05 | The system shall allow the user to delete a product so that it is no longer visible in their profile. |
| FN06 | The system shall allow the user to search for a product using keywords. |
| FN07 | The system should allow the user to register an account in the application in less than 5 steps. |
| FN08 | The system should allow the user to log in to the application using their institutional email or social media. |
| FN09 | The system should allow the user to filter all products by category, location, and price. |
| FN10 | The system should display all user profiles to other users. |
| FN11 | The system should allow users to leave reviews on products. |
| FN12 | The system should allow users to rate products using a star rating system. |
| FN13 | The system could allow users to save products to a favorites list for easy access later. |
| FN14 | The system could provide personal statistics on sales performance if the user sells products. |
| FN15 | The system could display metrics on how many times a user profile has been visited. |
| FN16 | The system could send notifications and alerts about new products, comments, or relevant activities. |
| FN17 | The system could allow users to contact sellers directly through the application. |
| FN18 | The system could provide a browsing and purchase history so users can review recently visited products. |
| FN19 | The system could allow administrators to moderate and remove reported fraudulent or inappropriate products. |
| FN20 | The system could generate activity and purchase trend reports to help users improve their sales. |

## 3.3 Usability Requirements

| UID  | Requirement Description |
|------|-------------------------|
| US01 | The web application shall maintain a consistent visual structure across all sections, using the same color palette and style. |
| US02 | The web application shall load quickly on any device with a stable internet connection. |
| US03 | The web application should provide clear feedback when actions such as adding or deleting a product are performed to confirm that the action was successful. |
| US04 | The web application should handle errors by providing clear and useful error messages to guide the user. |
| US05 | The web application should allow users to publish a product in less than 2 seconds under normal load conditions. |

---

## 3.4 Performance Requirements

| UID  | Requirement Description |
|------|-------------------------|
| PF01 | The web application shall load the home page within 3 seconds after login, displaying all available products. |
| PF02 | The web application shall save a product into the database within 2 seconds under normal conditions. |
| PF03 | The web application shall optimize database queries to retrieve product information within 500 milliseconds, ensuring fast response times. |
| PF04 | The web application shall support concurrent processing of at least 50 product creation/edition/deletion requests per second, ensuring scalability under high interaction. |
| PF05 | The web application shall maintain server response times below 1 second for 90% of requests, optimizing the overall user experience. |

---

## 3.5 Logical Database Requirements

| UID  | Requirement Description |
|------|-------------------------|
| DB01 | The User entity must be related to the Product entity in a one-to-many relationship, as a user can list multiple products. |
| DB02 | The Product entity must include attributes such as name, description, price, images, and availability status to ensure accessibility of information. |
| DB03 | The database must be optimized to handle a high volume of activity in the product table without affecting performance. |
| DB04 | Users must be able to access their product posting and sales history at any time to facilitate transaction management. |
| DB05 | Users will be limited to publishing up to 50 active products simultaneously in the first version of the platform, ensuring efficient database management. |

## 3.6 Design Constraints

EAFIT TRADE is a web-based platform, meaning it must be fully responsive for both desktop and mobile devices. The latest versions of technologies like React, Tailwind CSS, Django REST Framework, and SQLite will be used to ensure security and maintainability. However, older versions may be retained to avoid excessive reprogramming. Project limitations in time and expertise will be considered, prioritizing essential features like product management, user authentication, and AI recommendations. Complex implementations outside the core functionality will only be addressed once the system's foundation is stable.

# 4 Video

# 5 Project management
Weekly meetings: 

