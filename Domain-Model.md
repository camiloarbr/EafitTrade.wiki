![image](https://github.com/user-attachments/assets/b06718d7-6ba7-48ae-bce9-db28fbb02a53)

# 📌 Domain Model - EAFIT TRADE

## 🏗️ General Description  
The **Domain Model** defines four main entities: `User`, `Profile`, `Product`, and `Review`. These entities interact to manage users, products, and reviews within the platform.

## 🏛️ Entities and Relationships  

### 👤 User  
- Represents a registered user in the platform.  
- Attributes:  
  - `Password`: User’s password.  
  - `Name`: User’s name.  
  - `Email`: User’s email address.  
- Relationships:  
  - A user has a single `Profile`.  
  - A user can receive multiple `Reviews` from other users.  

---

### 🏠 Profile  
- Represents the public and commercial information of a user.  
- Attributes:  
  - `Product`: Products published by the user.  
  - `Description`: General description of the user/seller.  
  - `Contact Information`: Contact details.  
  - `Name`: User’s name.  
  - `Score`: Profile rating based on reviews.  
  - `Profile Photo`: Profile picture.  
- Relationships:  
  - A user has a single profile.  
  - A profile can publish multiple `Products`.  

---

### 📦 Product  
- Represents a product listed for sale on the platform.  
- Attributes:  
  - `Description`: Product description.  
  - `Price`: Product price.  
  - `Photo`: Product image.  
  - `Score`: Product rating based on reviews.  
  - `Name`: Product name.  
- Relationships:  
  - A `Profile` can publish multiple products.  
  - A `Product` can receive multiple `Reviews`.  

---

### ⭐ Review  
- Allows users to leave comments and rate products or profiles.  
- Attributes:  
  - `Comment`: User’s comment about the product or profile.  
  - `Score`: Rating given (e.g., from 1 to 5).  
- Relationships:  
  - A user can leave multiple reviews.  
  - Reviews can be associated with a `Product`.  



---
