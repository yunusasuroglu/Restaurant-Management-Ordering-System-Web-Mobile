# Pizzeria Basilikum

Pizzeria Basilikum is a multi-channel restaurant ordering system. Customers can browse the menu and place orders, staff can manage orders and content, and kitchen or service teams can track order progress.

This project brings the customer experience, restaurant operations, and order management together across web and mobile. The mobile app is built with Flutter and communicates with a Laravel-powered REST API. The screenshots below present example screens from the website, mobile app, and order terminal.

## Platforms and modules

| Component | Purpose |
| --- | --- |
| Website | Browse menu items, use the cart and ordering flow, manage an account, and track orders |
| Mobile customer app | Search and browse menu categories, configure products, manage the cart, pay, track orders, and manage an account |
| Mobile admin panel | Manage orders, edit menus and categories, view reports and analytics, handle messages, and update site settings |
| Order and printer terminal | View orders by status and support operational order updates; create and print receipts from the admin screens |
| Laravel API | Shared data and business logic for web and mobile clients, including authentication, menus, carts, orders, payments, admin operations, and notifications |

> The Laravel source code is not part of this Flutter repository. The API capabilities described here are based on the client services and endpoints used in this project. The API server must be set up separately.

## Features

### Customer experience

- Browse products and categories, search the menu, and choose product options
- Manage cart items and quantities
- Use the API as a guest or an authenticated user
- Complete delivery/address and payment steps during checkout
- Start payment flows with the PayPal WebView and Stripe SDK
- Track orders by order number and view order history and details
- Manage profile, addresses, password, and notifications

### Administration and terminal

- Route users to customer, admin, or printer/terminal screens based on their role
- View orders and order details, and update order statuses
- Create and edit menus, categories, and products; upload product images
- View admin reports and analytics
- Manage contact messages, notifications, and site settings
- View and print order receipts
- Support for local notifications

## System overview

The web and mobile experiences use the Laravel REST API to access shared menu, customer, cart, order, payment, administration, and notification features. The API supports authenticated sessions and guest ordering. Admin and terminal experiences use role-based access to show the tools needed for each operational role.

Payments integrate with Stripe and PayPal. Receipt output and local notifications support restaurant operations. API credentials and payment configuration should be managed securely for each deployment environment; secret keys should not be published in a public repository or embedded in a client application.

## Technology stack

- Flutter and Dart (Dart SDK: `^3.9.0`)
- REST API communication: `http`
- Local settings and session data: `shared_preferences`
- Payments: `flutter_stripe` and a PayPal WebView flow
- App links: `app_links`
- Receipt and report output: `pdf`, `printing`
- Local notifications: `flutter_local_notifications`
- Image selection: `image_picker`

## Screenshots

Screenshots are stored in the `readme-image/` directory and are referenced with relative paths so GitHub can render them in this README.

### Website

<img src="readme-image/pb-project-8.png" alt="Pizzeria Basilikum website home page" width="780">

Menu, product, cart, and account screens:

| Menu | Product details |
| --- | --- |
| <img src="readme-image/pb-project-9.png" alt="Website menu" width="430"> | <img src="readme-image/pb-project-10.png" alt="Website product details and cart" width="430"> |

| Cart | Login |
| --- | --- |
| <img src="readme-image/pb-project-11.png" alt="Website cart" width="430"> | <img src="readme-image/pb-project-12.png" alt="Website login" width="430"> |

Registration and admin panel:

| Registration | Admin panel |
| --- | --- |
| <img src="readme-image/pb-project-13.png" alt="Website registration" width="430"> | <img src="readme-image/pb-project-14.png" alt="Admin orders panel" width="430"> |
| <img src="readme-image/pb-project-15.png" alt="Admin finance and reporting screen" width="430"> | |

### Mobile app

| Home | Menu | Cart |
| --- | --- | --- |
| <img src="readme-image/pb-mobil-1.png" alt="Mobile home" width="180"> | <img src="readme-image/pb-mobil-2.png" alt="Mobile menu" width="180"> | <img src="readme-image/pb-mobil-3.png" alt="Mobile cart" width="180"> |

| Checkout | Order tracking | Account |
| --- | --- | --- |
| <img src="readme-image/pb-mobil-4.png" alt="Mobile checkout" width="180"> | <img src="readme-image/pb-mobil-5.png" alt="Mobile order tracking" width="180"> | <img src="readme-image/pb-mobil-6.png" alt="Mobile account" width="180"> |

The mobile app also includes an admin panel for order, menu, analytics, message, and site settings management. A mobile admin screenshot is not available yet.

### Order terminal

<img src="readme-image/printer.jpg" alt="Pizzeria Basilikum order terminal" width="280">

## License

Proprietary software. Copyright © 2026 Yunus Asuroglu. All rights reserved.

This software and its contents may not be copied, modified, distributed, sublicensed, or used commercially without prior written permission from the copyright owner.
