# MMstore React Native  Project 

# Project Overview

The objective of this project is to demonstrate React Native mobile application development by implementing the core functionalities of an e-commerce application using reusable components, navigation, state management, and responsive UI design.

The application is built with a modular folder structure and follows React Native development best practices.

# Included Features

- Home screen with featured products
- Search products by name
- Browse products by category
- Category-wise product filtering
- Product listing with images, price, and ratings
- Product Details screen with complete product information
- Add and remove products from Wishlist
- Add products to Shopping Cart
- Update product quantity in Cart
- Remove products from Cart
- Display total cart amount
- Checkout screen with order summary
- Order Success confirmation screen
- Responsive user interface for different screen sizes
- Bottom tab navigation for easy access to major screens
- Reusable React Native components
- State management using Context API
- Local product data with bundled assets
- TypeScript-based project structure
- Clean and organized folder architecture

# Image Implementation

The application uses **locally bundled images** to ensure reliable performance and a consistent user experience across Android, iOS, and Expo Go.

Images are organized inside the `assets` directory:

```text
assets/
├── banners/
├── categories/
└── products/
```
# Technologies Used

- React Native
- Expo SDK 54
- TypeScript
- React Navigation
- Context API
- Async Storage
- Expo Vector Icons

# Project Structure

```text
MMstore/
│
├── assets/
│   ├── banners/
│   ├── categories/
│   └── products/
│
├── src/
│   ├── components/
│   │   ├── CategoryCard.tsx
│   │   ├── CustomButton.tsx
│   │   ├── FilterModal.tsx
│   │   ├── ProductCard.tsx
│   │   └── SearchBar.tsx
│   │
│   ├── context/
│   │   ├── CartContext.tsx
│   │   ├── CategoryContext.tsx
│   │   └── WishlistContext.tsx
│   │
│   ├── data/
│   │   └── products.ts
│   │
│   ├── models/
│   │   └── Product.ts
│   │
│   ├── navigation/
│   │   ├── BottomTabs.tsx
│   │   └── RootNavigator.tsx
│   │
│   ├── screens/
│   │   ├── SplashScreen.tsx
│   │   ├── HomeScreen.tsx
│   │   ├── CategoriesScreen.tsx
│   │   ├── ProductScreen.tsx
│   │   ├── ProductDetailsScreen.tsx
│   │   ├── WishlistScreen.tsx
│   │   ├── CartScreen.tsx
│   │   ├── CheckoutScreen.tsx
│   │   └── OrderSuccessScreen.tsx
│   │
│   ├── services/
│   │   └── storage.ts
│   │
│   ├── styles/
│   │   ├── colors.ts
│   │   └── theme.ts
│   │
│   └── utils/
│       └── validation.ts
│
├── .gitignore
├── AGENTS.md
├── App.tsx
├── app.json
├── package.json
├── tsconfig.json
└── README.md
```
# Installation

## 1. Extract the Project

Extract the ZIP file and open the **MMstore** folder in Visual Studio Code.

The project directory should contain:

```text
assets/
src/
App.tsx
package.json
app.json
README.md
```
## 2. Open the VS Code terminal

Select:

```text
Terminal → New Terminal
```

Confirm that the terminal is in the folder containing `package.json`:

```powershell
dir
```

## 3. Install dependencies

```powershell
npm install
```

Then align Expo dependencies:

```powershell
npx expo install --fix
```

## 4. Validate the project

```powershell
npx expo-doctor
```
## 5. Run the application

```powershell
npx expo start --clear
```
For Phone:

1. Install Expo Go from the App Store.
2. Connect the Phone and PC to the same Wi-Fi.
3. Scan the QR code using the Phone Camera.
4. Open the project in Expo Go.

For browser testing:

```powershell
npm run web
```
For Android studio testing:

```powershell
npm run android
```
# Functional Testing

The application can be tested using the following flow:

1. Open the application.
2. Browse products on the Home screen.
3. Search for products.
4. Filter products by category.
5. View Product Details.
6. Add products to Wishlist.
7. Add products to Cart.
8. Update product quantities.
9. Remove products from Cart.
10. Complete the Checkout process.
11. Verify the Order Success screen.
