# Turbo Phone

A mobile-first single-page e-commerce starter for a phone and accessories store.

## Included
- Responsive customer storefront, search, category filters, product cards and details
- Wishlist and cart with quantity controls
- Email/password sign-up and sign-in using Firebase Authentication
- User profile editing and profile image upload to Firebase Storage
- Checkout that skips address fields for digital-only orders
- Order history and status display
- Admin dashboard gated by Firebase custom claim `admin: true`
- Product management, stock overview, recent orders and order status updates
- Firestore and Storage security rules

## 1. Configure Firebase
1. Create a Firebase project at https://console.firebase.google.com/
2. Add a Web App and copy its config into `firebase-config.js`.
3. In Authentication > Sign-in method, enable Email/Password.
4. Create a Cloud Firestore database.
5. Enable the Storage bucket.
6. Publish `firestore.rules` in Firestore > Rules.
7. Publish `storage.rules` in Storage > Rules.

The app uses the Firebase modular browser SDK from Google's CDN. The current setup pattern follows the official Firebase web setup docs: https://firebase.google.com/docs/web/setup

## 2. Secure admin access
Admin is **not** determined by a public email or a client-side password. An administrator must be granted the Firebase Authentication custom claim `admin: true` from a trusted server environment using the Firebase Admin SDK. See:
https://firebase.google.com/docs/auth/admin/custom-claims

Do not put a service-account JSON/private key in this repository or in browser code. Until the claim is assigned, the Admin page correctly denies dashboard access.

## 3. Publish with GitHub Pages
In repository Settings > Pages, choose Deploy from a branch, select `main` and `/ (root)`, then Save. The site will be served from the repository's GitHub Pages URL.

## Notes
- Without Firebase config, the storefront runs in demo mode with sample products; cart and wishlist are stored in this browser only.
- Live customer accounts, cloud orders, inventory management and image uploads require Firebase setup.
- This is a starter version. Before accepting real payments, add a trusted payment provider/backend, server-side stock validation, order notifications, and automated tests. Do not collect card details directly in this app.
