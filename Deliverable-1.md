# Introduction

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
