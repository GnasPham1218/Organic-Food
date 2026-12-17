<h1 align="center">Organic Food – E-commerce Platform</h1>

<p align="center">
  Online store for organic food: a customer website, an admin site and a REST API.<br>
  Built with Spring Boot, React and MySQL.
</p>

<p align="center">
  <a href="#screenshots">Screenshots</a> ·
  <a href="#getting-started">Getting started</a> ·
  <a href="https://github.com/GnasPham1218/Organic_Mobile_App">Mobile app repo</a>
</p>

This is the web and backend part of our graduation project at Ho Chi Minh City University of Industry and Trade (HUIT). The [React Native app](https://github.com/GnasPham1218/Organic_Mobile_App) uses the same API.

## Screenshots

### Customer website

<table>
  <tr>
    <td align="center" valign="top" width="50%"><img src="docs/screenshots/home.jpg" alt="Home page" width="420"><br><sub>Home</sub></td>
    <td align="center" valign="top" width="50%"><img src="docs/screenshots/products.jpg" alt="Product list with filters page" width="420"><br><sub>Product list with filters</sub></td>
  </tr>
  <tr>
    <td align="center" valign="top" width="50%"><img src="docs/screenshots/product-detail.jpg" alt="Product detail page" width="420"><br><sub>Product detail</sub></td>
    <td align="center" valign="top" width="50%"><img src="docs/screenshots/cart.jpg" alt="Cart page" width="420"><br><sub>Cart</sub></td>
  </tr>
  <tr>
    <td align="center" valign="top" width="50%"><img src="docs/screenshots/checkout.jpg" alt="Checkout page" width="420"><br><sub>Checkout</sub></td>
    <td align="center" valign="top" width="50%"><img src="docs/screenshots/order-tracking.jpg" alt="Order tracking page" width="420"><br><sub>Order tracking</sub></td>
  </tr>
</table>

<details>
<summary><b>Shopping and orders (13 more)</b></summary>
<br>

<table>
  <tr>
    <td align="center" valign="top" width="50%"><img src="docs/screenshots/category-menu.jpg" alt="Category menu page" width="420"><br><sub>Category menu</sub></td>
    <td align="center" valign="top" width="50%"><img src="docs/screenshots/product-description.jpg" alt="Product description page" width="420"><br><sub>Product description</sub></td>
  </tr>
  <tr>
    <td align="center" valign="top" width="50%"><img src="docs/screenshots/product-information.jpg" alt="Product information page" width="420"><br><sub>Product information</sub></td>
    <td align="center" valign="top" width="50%"><img src="docs/screenshots/product-reviews.jpg" alt="Product reviews page" width="420"><br><sub>Product reviews</sub></td>
  </tr>
  <tr>
    <td align="center" valign="top" width="50%"><img src="docs/screenshots/certificate-detail.jpg" alt="Certificate of a product page" width="420"><br><sub>Certificate of a product</sub></td>
    <td align="center" valign="top" width="50%"><img src="docs/screenshots/vouchers.jpg" alt="Vouchers page" width="420"><br><sub>Vouchers</sub></td>
  </tr>
  <tr>
    <td align="center" valign="top" width="50%"><img src="docs/screenshots/payment-confirm.jpg" alt="Payment details page" width="420"><br><sub>Payment details</sub></td>
    <td align="center" valign="top" width="50%"><img src="docs/screenshots/qr-payment.jpg" alt="QR bank transfer page" width="420"><br><sub>QR bank transfer</sub></td>
  </tr>
  <tr>
    <td align="center" valign="top" width="50%"><img src="docs/screenshots/order-success.jpg" alt="Order placed page" width="420"><br><sub>Order placed</sub></td>
    <td align="center" valign="top" width="50%"><img src="docs/screenshots/order-history.jpg" alt="Order history page" width="420"><br><sub>Order history</sub></td>
  </tr>
  <tr>
    <td align="center" valign="top" width="50%"><img src="docs/screenshots/return-request.jpg" alt="Return request page" width="420"><br><sub>Return request</sub></td>
    <td align="center" valign="top" width="50%"><img src="docs/screenshots/certificates.jpg" alt="Certificates page" width="420"><br><sub>Certificates</sub></td>
  </tr>
  <tr>
    <td align="center" valign="top" width="50%"><img src="docs/screenshots/about.jpg" alt="About us page" width="420"><br><sub>About us</sub></td>
  </tr>
</table>
</details>

<details>
<summary><b>Account pages (8 more)</b></summary>
<br>

<table>
  <tr>
    <td align="center" valign="top" width="50%"><img src="docs/screenshots/sign-in.jpg" alt="Sign in page" width="420"><br><sub>Sign in</sub></td>
    <td align="center" valign="top" width="50%"><img src="docs/screenshots/sign-up.jpg" alt="Sign up page" width="420"><br><sub>Sign up</sub></td>
  </tr>
  <tr>
    <td align="center" valign="top" width="50%"><img src="docs/screenshots/verify-otp.jpg" alt="Email OTP page" width="420"><br><sub>Email OTP</sub></td>
    <td align="center" valign="top" width="50%"><img src="docs/screenshots/forgot-password.jpg" alt="Forgot password page" width="420"><br><sub>Forgot password</sub></td>
  </tr>
  <tr>
    <td align="center" valign="top" width="50%"><img src="docs/screenshots/reset-otp.jpg" alt="Reset password OTP page" width="420"><br><sub>Reset password OTP</sub></td>
    <td align="center" valign="top" width="50%"><img src="docs/screenshots/new-password.jpg" alt="New password page" width="420"><br><sub>New password</sub></td>
  </tr>
  <tr>
    <td align="center" valign="top" width="50%"><img src="docs/screenshots/profile.jpg" alt="Profile page" width="420"><br><sub>Profile</sub></td>
    <td align="center" valign="top" width="50%"><img src="docs/screenshots/addresses.jpg" alt="Delivery addresses page" width="420"><br><sub>Delivery addresses</sub></td>
  </tr>
</table>
</details>

### Admin site

<table>
  <tr>
    <td align="center" valign="top" width="50%"><img src="docs/screenshots/admin-products.jpg" alt="Products page" width="420"><br><sub>Products</sub></td>
    <td align="center" valign="top" width="50%"><img src="docs/screenshots/admin-orders.jpg" alt="Orders page" width="420"><br><sub>Orders</sub></td>
  </tr>
  <tr>
    <td align="center" valign="top" width="50%"><img src="docs/screenshots/admin-receipts.jpg" alt="Stock receipts page" width="420"><br><sub>Stock receipts</sub></td>
    <td align="center" valign="top" width="50%"><img src="docs/screenshots/admin-vouchers.jpg" alt="Vouchers page" width="420"><br><sub>Vouchers</sub></td>
  </tr>
  <tr>
    <td align="center" valign="top" width="50%"><img src="docs/screenshots/admin-returns.jpg" alt="Returns page" width="420"><br><sub>Returns</sub></td>
    <td align="center" valign="top" width="50%"><img src="docs/screenshots/admin-permissions.jpg" alt="Roles and permissions page" width="420"><br><sub>Roles and permissions</sub></td>
  </tr>
</table>

<details>
<summary><b>Admin pages (5 more)</b></summary>
<br>

<table>
  <tr>
    <td align="center" valign="top" width="50%"><img src="docs/screenshots/admin-customers.jpg" alt="Customers page" width="420"><br><sub>Customers</sub></td>
    <td align="center" valign="top" width="50%"><img src="docs/screenshots/admin-employees.jpg" alt="Employees page" width="420"><br><sub>Employees</sub></td>
  </tr>
  <tr>
    <td align="center" valign="top" width="50%"><img src="docs/screenshots/admin-categories.jpg" alt="Categories page" width="420"><br><sub>Categories</sub></td>
    <td align="center" valign="top" width="50%"><img src="docs/screenshots/admin-suppliers.jpg" alt="Suppliers page" width="420"><br><sub>Suppliers</sub></td>
  </tr>
  <tr>
    <td align="center" valign="top" width="50%"><img src="docs/screenshots/admin-backup.jpg" alt="Backup and restore page" width="420"><br><sub>Backup and restore</sub></td>
  </tr>
</table>
</details>

<sub>Personal and payment details are hidden in these screenshots.</sub>

## Features

### Customers

- **Account:** sign up with an email OTP, reset a password, manage the profile and delivery addresses
- **Products:** search, browse by category, filter by price and certificate, sort, read and write reviews
- **Cart and checkout:** apply a voucher, see VAT and shipping fees before paying
- **Payment:** cash on delivery, or a bank transfer QR code through payOS. A webhook updates the order once it is paid
- **Orders:** follow the order status, print the invoice, buy again, request a refund or an exchange with photos

### Staff and administrators

- **Dashboard:** monthly revenue, new customers, recent orders and best-selling products
- **Catalog:** products, categories, suppliers and certificates
- **Sales:** orders, returns and vouchers
- **Stock:** receipts for goods coming in from suppliers
- **Users:** customers, employees, roles and permissions
- **System:** back up and restore the database

## Tech stack

| Area | Technology |
|---|---|
| Backend | Java 17, Spring Boot 3.5, Spring Security with JWT, Spring Data JPA, MapStruct, Lombok |
| Database | MySQL 8 |
| Frontend | React 19, TypeScript, Vite, Tailwind CSS, Ant Design, Recharts |
| Payment | payOS |
| Email | Spring Mail over Gmail SMTP |

## Getting started

You need Java 17 or newer, Maven, Node.js 20.19 or newer, and MySQL 8.

### 1. Database

```sql
CREATE DATABASE organic_store CHARACTER SET utf8mb4;
```

Hibernate creates the tables the first time the backend starts. The repo does not include sample data, and sign-up needs a role named `CUSTOMER` in the database.

### 2. Backend

Create `backend/.env` with your own values. Git ignores this file.

```properties
spring.datasource.username=your_mysql_user
spring.datasource.password=your_mysql_password
spring.mail.username=your_email@gmail.com
spring.mail.password=your_gmail_app_password
PAYOS_CLIENT_ID=your_client_id
PAYOS_API_KEY=your_api_key
PAYOS_CHECKSUM_KEY=your_checksum_key
```

```bash
cd backend
mvn spring-boot:run
```

The API runs at `http://localhost:8080`.

### 3. Frontend

```bash
cd frontend
npm install
npm run dev
```

Open `http://localhost:5173`. The admin site is at `/admin`. The API address is set in `frontend/.env.development`.

payOS can only call the webhook on a public address. To test payments locally, expose port 8080 with a tunnel such as ngrok and register `https://<your-tunnel>/api/v1/payments/webhook` in payOS.

## Project structure

```text
backend/src/main/java/com/example/backend/
  controller/   REST endpoints
  service/      business logic
  repository/   database queries
  domain/       entities, requests and responses
  mapper/       MapStruct mappers
  config/       security, CORS, payment and async settings
frontend/src/
  pages/        client, account, auth and admin pages
  components/   shared and page components
  service/      API calls
upload/         product and certificate images
```

## Known limitations

- The Google and Facebook sign-in buttons are not connected yet.
- There are very few automated tests.

## Team

- **Pham Thanh Phuoc Sang** – [GnasPham1218](https://github.com/GnasPham1218)
- **Le Hien Vu** – [vudev1412](https://github.com/vudev1412)
