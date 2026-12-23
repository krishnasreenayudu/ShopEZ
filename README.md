# ShopEZ
A Full-Stack E-Commerce Web Application
# ShopEZ – E-Commerce Web Application

ShopEZ is a full-stack e-commerce web application designed to provide users with a simple and convenient online shopping experience. It supports product management, user authentication, shopping cart operations, order management, and product reviews.

## Features

- **User Authentication:** User registration and login.
- **Product Management:** Browse and manage products.
- **Shopping Cart:** Add and manage products in the cart.
- **Order Management:** Place and manage customer orders.
- **Product Reviews:** Submit and manage product reviews.
- **Database Integration:** Store user, product, order, and review information.

##Technologies Used

**Frontend:**
- React
- JavaScript
- Vite
- CSS

**Backend:**
- Node.js
- Express.js


## 📁 Project Structure

```text
ShopEZ/
│
├── backend/
│   ├── config/
│   │   └── db.js
│   ├── controllers/
│   │   ├── authController.js
│   │   ├── orderController.js
│   │   ├── productController.js
│   │   └── reviewController.js
│   ├── middleware/
│   │   └── authMiddleware.js
│   ├── models/
│   │   ├── Order.js
│   │   ├── Product.js
│   │   ├── Review.js
│   │   └── User.js
│   ├── migrate-orders.js
│   ├── server.js
│   ├── package.json
│   └── package-lock.json
│
├── package.json
├── package-lock.json
├── vite.config.mjs
├── ShopEZ_User_Guide.md
└── README.md
```
