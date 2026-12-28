# FoodShield

Responsive agricultural dashboard built with React, TypeScript, Vite, Lucide icons, and Recharts.

## Workspaces

The sidebar routes to dedicated Agriculture, Storage, Food Waste, Market Prices, Urgency, and About views. Demo charts, filters, warehouse search, waste reports, and alert response statuses are provided; waste reports and alert statuses are saved in the current browser.

All operational figures are sample data. Market prices and emergency alerts are not live feeds, and the interface is not an authoritative source for agricultural or emergency decisions.

## Run locally

```sh
npm install
npm run dev
npm run build
```

## Firebase sign-in setup

The sign-in screen supports creating an account and signing in with Firebase Authentication using email and password. Firebase validates credentials and manages the signed-in session; passwords are never saved in browser storage by this app.

1. Create a Firebase project and register a Web app.
2. In Firebase Console, enable **Authentication → Sign-in method → Email/Password**.
3. Copy `.env.example` to `.env.local` and add the Web app's `apiKey`, `authDomain`, `projectId`, and `appId`.
4. Restart the Vite development server.

Enter these values as `VITE_FIREBASE_...=value` lines, as shown in `.env.example`; do not paste Firebase's generated `const firebaseConfig = { ... }` JavaScript snippet into the env file.

The Firebase Web config is public client configuration, not a service-account key. Never put service-account credentials in this frontend. HSN lookup results, purchasing lists, prices, alert needs, and photos are illustrative sample data and should be verified before use.