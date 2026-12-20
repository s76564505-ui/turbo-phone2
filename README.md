# Turbo Phone

Mobile-first single-page phone and accessories storefront with a customer area and a protected admin dashboard.

## Customer features
- Responsive storefront, search, categories, product cards and product details
- Wishlist and cart quantity controls
- Firebase email/password sign-up and sign-in
- Profile name and profile image URL editing
- Checkout with delivery address for physical items; digital-only orders skip shipping
- Order history and status tracking

## Admin features
- Protected admin sign-in using a Firebase Authentication custom claim
- Sales/order/product/stock overview
- Product create/edit/delete and inventory fields
- Order status updates
- Category, banner and seller records management
- Registered customer list

## Firebase setup
1. Add a Firebase Web App and configure `firebase-config.js`.
2. Enable Email/Password in Authentication.
3. Create Cloud Firestore.
4. Publish `firestore.rules` from Firebase Console > Firestore Database > Rules.
5. Firebase Storage is intentionally not required. Product and profile images currently use image URLs so the project can remain on the no-billing setup.

## Admin security
The dashboard and write rules require the Firebase Authentication custom claim `admin: true`. This claim must be assigned from a trusted environment using the Firebase Admin SDK. Do not place a service-account private key in this repository or in browser code. Until the claim is assigned, admin access is denied.

Official guidance: https://firebase.google.com/docs/auth/admin/custom-claims

## Deploy
GitHub Actions publishes the static site to GitHub Pages on pushes to `main`. If Pages is not enabled yet, open repository Settings > Pages and select GitHub Actions as the build/deployment source.

## Important
This is not a payment processor. Orders are stored in Firestore; no card details are collected. Before accepting real payments or fulfilling orders at scale, add server-side stock validation, payment integration, order notifications and operational testing.
