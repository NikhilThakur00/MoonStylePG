# Moonstyle Luxury PG — deployment-ready project

This is the Vite + React website from the supplied project, with deployment configuration for Vercel and Firebase Hosting.

## Run locally

Prerequisites: Node.js 20.19+ or 22.12+ (Vite 8 requirement) and npm.

```bash
npm install
npm run dev
```

Open the local URL printed by Vite (the project defaults to port 3000).

## Build and test the production bundle

```bash
npm run build
npm run preview
```

The production files are generated in `dist/`.

## Publish free with Vercel (recommended)

1. Create a GitHub repository and upload the contents of this folder (the files inside this folder, not the ZIP itself).
2. Sign in at https://vercel.com/ using GitHub and choose **Add New → Project**.
3. Import the repository. Vercel detects Vite automatically; the included `vercel.json` sets the build command to `npm run build` and output folder to `dist`.
4. Click **Deploy**. Vercel will provide a public `*.vercel.app` URL.
5. In Firebase Console → Authentication → Settings → Authorized domains, add the exact Vercel hostname (without `https://` or a path).
6. Open the deployed URL and test Google sign-in, public pages, enquiry submission, and the admin dashboard.

Vercel redeploys automatically when you push later changes to the connected GitHub branch.

## Firebase setup and security

This app initializes Firebase from `firebase-applet-config.json`. That file contains browser-side Firebase project configuration. Firebase web API keys are not service-account credentials, but you should still restrict the key in Google Cloud Console to the APIs and website referrers you use. Never put a service-account JSON file or private server key in this frontend repository.

The included `firestore.rules` file is the project's Firestore security policy. Review it before going live and deploy it to the **same Firebase project/database** referenced by `firebase-applet-config.json`. You can deploy rules using the Firebase CLI after signing in and selecting the correct project:

```bash
npm install -g firebase-tools
firebase login
firebase use --add
firebase deploy --only firestore:rules
```

Do not deploy rules to a different project by mistake. Confirm the selected project ID before deployment. The app currently uses Google popup authentication; the authorized-domain step above is required for the live site.

## Optional: Firebase Hosting instead of Vercel

The included `firebase.json` configures Firebase Hosting to publish `dist/` and route page requests to `index.html`.

```bash
npm run build
firebase login
firebase use --add
firebase deploy --only hosting
```

Firebase Hosting and Vercel are alternative hosting choices; you do not need to deploy to both.

## Environment variables

No Gemini API key is referenced by the current client source files. Do not add a private Gemini key as a `VITE_*` variable: Vite exposes `VITE_*` values to browser code. If Gemini functionality is added later, call it through a server-side function and keep its key in that server environment.

## Important before launch

- Confirm the Firebase project and Firestore database are the intended production project.
- Verify the Firestore rules match the data operations used by the site.
- Add the deployed hostname to Firebase Authentication authorized domains.
- Restrict the Firebase browser API key by API and HTTP referrer in Google Cloud Console.
- Test admin access with an authorized, email-verified Google account.
