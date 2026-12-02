# Kaksha — Tuition and Coaching Center Manager

Kaksha helps tuition and coaching centers manage students, academics, fees, expenses, staff, and parent communication. It runs as a responsive React web app and can be installed as a web app or packaged for Android with Capacitor.

## Features

- **Students:** student profiles, batches, photos, active/left records, bulk CSV import, and student detail pages
- **Academics:** attendance, attendance alerts, exams and marks, homework, and a month calendar for exams and dated notices
- **Money:** fee tracking, payment history and receipts, monthly dues, expenses/income, trend charts, and CSV exports
- **Reminders and updates:** WhatsApp fee and absence reminders, notices, notifications, and an updates feed
- **Staff and organizations:** solo teacher mode or a shared organization with a center head and teachers, join codes, teacher assignments and salary records, and a suggestions inbox
- **Parent portal:** parents link to their child or children using a code from the center, then view attendance, marks, fees, homework, and messages from the center head
- **Search and onboarding:** global search, first-run checklist, guided tour, and release notes
- **Offline support:** Firestore persistence keeps cached data available and queues supported changes for sync when the device reconnects
- **Installable web app and Android wrapper:** web manifest, service worker, Capacitor Android project, and native navigation handling

Navigation is grouped into **Academics**, **Money**, **Updates**, and **Inbox**, with separate Students, Teachers, Profile, and Parent areas based on account role.

## Technology

- React 18 and Vite
- Firebase Authentication and Cloud Firestore
- Capacitor 8 for Android
- Recharts, Lucide, React Router, Papa Parse, and React Easy Crop

## Requirements

- Node.js and npm (Node.js 20 or later recommended)
- A Firebase project with Email/Password Authentication and Cloud Firestore enabled
- Android Studio and an Android SDK only if building the Android app locally

## Set up Firebase

1. Create a Firebase project.
2. In **Authentication → Sign-in method**, enable **Email/Password**.
3. Create a Cloud Firestore database.
4. Register a web app in **Project settings → General → Your apps** and copy the Firebase web configuration.
5. Publish the rules from [`firestore.rules`](firestore.rules) in **Firestore Database → Rules**. These rules are part of the app's role and organization access model; do not replace them with a generic rule that allows every signed-in user to read and write all records.
6. Create your first login through the app and complete onboarding as a center head or solo teacher. The head can create the organization and share its join code with staff. Parents use a parent access code generated from a student's profile.

Firestore may prompt you to create indexes the first time certain lists are opened. Follow the Firebase Console link in the error to create the requested index.

## Run locally

From the project root, create your local environment file:

```bash
cp .env.example .env
```

On Windows PowerShell, use:

```powershell
Copy-Item .env.example .env
```

Fill in the Firebase web app settings in `.env`:

```dotenv
VITE_FIREBASE_API_KEY=...
VITE_FIREBASE_AUTH_DOMAIN=...
VITE_FIREBASE_PROJECT_ID=...
VITE_FIREBASE_STORAGE_BUCKET=...
VITE_FIREBASE_MESSAGING_SENDER_ID=...
VITE_FIREBASE_APP_ID=...
```

Then install packages and start Vite:

```bash
npm install
npm run dev
```

Open <http://localhost:5173>. The Vite server is configured to listen on the network (`host: true`) and port `5173`.

Useful scripts:

```bash
npm run build    # production web build in dist/
npm run preview  # serve the production build locally
```

There is no separate backend server in this project; the client uses Firebase Authentication and Firestore directly.

## Firestore offline behavior

The app enables Firestore's persistent local cache. Previously loaded data can be read while offline, and supported Firestore writes are queued for synchronization after reconnection. Offline behavior depends on the data being cached on that device. The service worker tries the network first and falls back to a cached response, but the current worker does not pre-cache assets or add successful network responses to its cache. It therefore does not guarantee an offline page shell.

## Deploy the web app

Build the project with `npm run build` and deploy the contents of `dist/` to a static hosting provider. The repository includes `public/_redirects` for single-page-app routing on hosts that support Netlify-style redirects. Configure Firebase Authentication's authorized domains to include the deployed hostname.

The Firebase web configuration is included in the browser build. Protect data with Firestore Security Rules and Firebase's project settings; never put service-account credentials in this frontend project. Review Firestore usage, backups, and billing limits for your deployment.

## Build the Android app

The Capacitor project is already present under `android/`. Its current [`capacitor.config.json`](capacitor.config.json) contains a `server.url` that points the native wrapper at the hosted Kaksha site. As configured, the Android app loads that hosted site rather than the local `dist/` bundle. Deploy the web app first and verify the configured URL is the intended production site.

To prepare and open the Android project:

```bash
npm install
npm run build
npx cap sync android
npx cap open android
```

In Android Studio, let Gradle sync, select a build variant, then use **Build → Build Bundle(s) / APK(s)** to create a test build. For a Play Store release, generate a signed Android App Bundle (AAB) and keep the signing key safe for future updates.

If you want the Android app to bundle the built site instead of loading a hosted site, remove the `server.url` entry from `capacitor.config.json`, then run `npm run build` and `npx cap sync android` again. The resulting app will use `webDir: "dist"`.

## Data access and privacy

The app uses Firebase Authentication and Cloud Firestore. Role, organization, and linked-student access is enforced by [`firestore.rules`](firestore.rules): parent accounts are scoped to linked students, organization teachers have limited permissions, and sensitive salary and finance data is restricted. Review and deploy the checked-in rules whenever they change.

Student and profile photos are compressed and stored in Firestore by the app, rather than Firebase Storage. WhatsApp reminders open a prefilled message or the device share flow; they do not send automatically through a paid WhatsApp Business API.

Keep a backup plan for the Firebase project and its Firestore data. Offline persistence is a device cache and is not a substitute for backups.

## Repository layout

```text
.
├── android/                 # Capacitor Android project
├── public/                  # Icons, web manifest, service worker, redirects
├── src/
│   ├── components/          # Shared UI, navigation, dialogs, and shells
│   ├── context/             # Authentication and role state
│   ├── pages/               # Student, academics, money, updates, inbox, parent pages
│   ├── utils/               # Dates, CSV, messages, receipts, sharing
│   ├── App.jsx              # Routes and role-protected screens
│   └── firebase.js          # Firebase initialization and Firestore cache
├── firestore.rules          # Firestore access control
├── capacitor.config.json    # Android app ID, web directory, hosted URL
└── package.json             # Scripts and dependencies
```

