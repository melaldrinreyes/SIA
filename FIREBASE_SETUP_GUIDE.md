# Firebase Authentication Setup Guide

## 🔥 Current Status
- ✅ Firebase SDK installed (v12.4.0)
- ✅ Firebase credentials configured in `src/firebase/config.js`
- ✅ Auth store implemented with RBAC
- ⚠️ Firebase Console setup needed

## 📋 Step-by-Step Setup

### Step 1: Enable Firebase Authentication

1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Select your project: **agrisense-18fa0**
3. Click **Build** → **Authentication** in the left sidebar
4. Click **Get Started** button
5. Enable **Email/Password** sign-in method:
   - Click on **Email/Password** under Sign-in providers
   - Toggle **Enable** to ON
   - Click **Save**
6. Enable **Google** sign-in method:
   - Click on **Google** under Sign-in providers
   - Toggle **Enable** to ON
   - Set a project support email (your email)
   - Click **Save**

### Step 2: Create Firestore Database

1. In Firebase Console, click **Build** → **Firestore Database**
2. Click **Create Database**
3. Choose **Start in test mode** (for development)
4. Select your preferred location (e.g., asia-southeast1)
5. Click **Enable**

### Step 3: Set Up Firestore Collections

After Firestore is enabled, we need to create the initial structure:

#### Create `users` Collection:
1. Click **Start collection**
2. Collection ID: `users`
3. Add first document with Document ID: `auto-generated`
4. Add these fields:
   - `email` (string): "admin@agrisense.com"
   - `name` (string): "Admin User"
   - `role` (string): "admin"
   - `permissions` (array): ["view:dashboard", "view:map", "view:charts", "edit:data", "delete:data", "manage:users", "manage:settings"]
   - `createdAt` (timestamp): Click "Use timestamp"
5. Click **Save**

#### Create `weatherData` Collection:
1. Click **Start collection**
2. Collection ID: `weatherData`
3. Add sample document:
   - Document ID: auto-generated
   - `location` (string): "Calapan, Mindoro"
   - `temperature` (number): 28.5
   - `humidity` (number): 75
   - `rainfall` (number): 12.3
   - `timestamp` (timestamp): Click "Use timestamp"
   - `lat` (number): 12.7470
   - `lng` (number): 121.4878
4. Click **Save**

### Step 4: Update Firestore Security Rules

1. Click **Rules** tab in Firestore Database
2. Replace the default rules with:

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    
    // Helper function to check if user is authenticated
    function isSignedIn() {
      return request.auth != null;
    }
    
    // Helper function to get user data
    function getUserData() {
      return get(/databases/$(database)/documents/users/$(request.auth.uid)).data;
    }
    
    // Helper function to check user role
    function hasRole(role) {
      return isSignedIn() && getUserData().role == role;
    }
    
    // Helper function to check if user has permission
    function hasPermission(permission) {
      return isSignedIn() && permission in getUserData().permissions;
    }
    
    // Users collection rules
    match /users/{userId} {
      // Anyone can create a user document (for registration)
      allow create: if isSignedIn();
      
      // Users can read their own data
      allow read: if isSignedIn() && request.auth.uid == userId;
      
      // Only admins can read all users
      allow read: if hasRole('admin');
      
      // Users can update their own data (except role and permissions)
      allow update: if isSignedIn() && 
                      request.auth.uid == userId &&
                      !request.resource.data.diff(resource.data).affectedKeys().hasAny(['role', 'permissions']);
      
      // Only admins can update roles and permissions
      allow update: if hasRole('admin');
      
      // Only admins can delete users
      allow delete: if hasRole('admin');
    }
    
    // Weather data collection rules
    match /weatherData/{dataId} {
      // Anyone authenticated can read weather data
      allow read: if isSignedIn();
      
      // Only users with edit:data permission can create
      allow create: if hasPermission('edit:data');
      
      // Only users with edit:data permission can update
      allow update: if hasPermission('edit:data');
      
      // Only users with delete:data permission can delete
      allow delete: if hasPermission('delete:data');
    }
    
    // Default deny all other access
    match /{document=**} {
      allow read, write: if false;
    }
  }
}
```

3. Click **Publish**

### Step 5: Create Demo User Accounts

Use the script I've created (`scripts/createDemoUsers.js`) to create demo accounts:

```powershell
cd scripts
node createDemoUsers.js
```

This will create 4 demo accounts:
- **Admin**: admin@agrisense.com / admin123
- **Manager**: manager@agrisense.com / manager123
- **Operator**: operator@agrisense.com / operator123
- **Viewer**: viewer@agrisense.com / viewer123

### Step 6: Test Authentication Flow

1. Open your app at http://localhost:8080
2. Click **Sign In** on the Hero page
3. Try logging in with any demo account
4. Try **Sign in with Google** button
5. Try creating a new account via **Create Free Account** (should create viewer role)
6. Test Google Sign Up from registration page
7. Verify you're redirected based on role

## 🔐 Authentication Methods

Your app now supports **two authentication methods**:

### 1. Email/Password Authentication
- Traditional username and password login
- Demo accounts available:
  - **admin@agrisense.com** / admin123
  - **manager@agrisense.com** / manager123
  - **operator@agrisense.com** / operator123
  - **viewer@agrisense.com** / viewer123
- Users can create accounts via `/register` (always creates viewer role)

### 2. Google Sign-In
- One-click authentication with Google account
- Available on both `/login` and `/register` pages
- New Google users automatically get **viewer** role
- Existing Google users sign in with their existing role
- No password required - managed by Google
- Photo and display name automatically imported from Google profile

## 🎨 User Interface Updates

**Login Page (`/login`)**
- Email/password form for staff members
- "Sign in with Google" button
- Demo account quick-fill buttons
- Toggle to switch to registration mode
- "Sign up with Google" option in register mode

**User Registration Page (`/register`)**
- Email/password registration form
- "Sign up with Google" button (requires terms acceptance)
- Always creates viewer/user accounts
- Redirects to user dashboard after registration

**How it works:**
1. User clicks "Sign in/up with Google"
2. Google popup opens for authentication
3. User selects Google account
4. If new user: Creates Firestore profile with viewer role
5. If existing user: Loads existing profile and role
6. Redirects to appropriate dashboard based on role

## 🔒 Security Best Practices (Optional)

### Move Credentials to Environment Variables

Currently, your Firebase credentials are hardcoded in `src/firebase/config.js`. For better security:

1. Update `src/firebase/config.js`:

```javascript
import { initializeApp } from 'firebase/app';
import { getAuth } from 'firebase/auth';
import { getFirestore } from 'firebase/firestore';
import { getStorage } from 'firebase/storage';

const firebaseConfig = {
  apiKey: import.meta.env.VITE_FIREBASE_API_KEY,
  authDomain: import.meta.env.VITE_FIREBASE_AUTH_DOMAIN,
  projectId: import.meta.env.VITE_FIREBASE_PROJECT_ID,
  storageBucket: import.meta.env.VITE_FIREBASE_STORAGE_BUCKET,
  messagingSenderId: import.meta.env.VITE_FIREBASE_MESSAGING_SENDER_ID,
  appId: import.meta.env.VITE_FIREBASE_APP_ID
};

const app = initializeApp(firebaseConfig);
const auth = getAuth(app);
const db = getFirestore(app);
const storage = getStorage(app);

export { auth, db, storage };
```

2. Update `.env.local` with your actual values:

```env
VITE_FIREBASE_API_KEY=AIzaSyCIq5Cf9Zt3_6vsMSmmF9PIcv4p9qZxaDM
VITE_FIREBASE_AUTH_DOMAIN=agrisense-18fa0.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=agrisense-18fa0
VITE_FIREBASE_STORAGE_BUCKET=agrisense-18fa0.firebasestorage.app
VITE_FIREBASE_MESSAGING_SENDER_ID=334699803568
VITE_FIREBASE_APP_ID=1:334699803568:web:bf80ac2be7f89f70ed4a37
```

3. Add `.env.local` to `.gitignore` (if not already)

## 📱 Testing Role-Based Access

### Admin Account
- Can access: Dashboard, Map, Charts
- Can: View, Edit, Delete data
- Can: Manage users and settings

### Manager Account
- Can access: Dashboard, Map, Charts
- Can: View, Edit data
- Cannot: Delete data, Manage users/settings

### Operator Account
- Can access: Dashboard, Map, Charts
- Can: View data
- Cannot: Edit, Delete, Manage anything

### Viewer Account (Regular Users)
- Can access: User Dashboard only
- Can: View limited weather data
- Cannot: Access admin features

## 🐛 Troubleshooting

### Error: "Firebase: Error (auth/operation-not-allowed)"
- Make sure Email/Password authentication is enabled in Firebase Console

### Error: "Missing or insufficient permissions"
- Check Firestore security rules are published
- Verify user document has correct role and permissions

### Users not redirected after login
- Check `authStore.js` initialization
- Verify router guards in `router/guards.js`

### Registration creates account but doesn't add to Firestore
- Check Firestore rules allow creation
- Verify `authStore.js` register method creates user document

## 🎯 Next Steps

After completing this setup:

1. ✅ Test all 4 demo accounts
2. ✅ Create a new user via public registration
3. ✅ Verify role-based dashboard access
4. ✅ Test navigation guards on protected routes
5. ✅ Add real weather data to Firestore
6. ✅ Connect weather store to Firestore
7. ✅ Set up Firestore listeners for real-time updates

## 📚 Additional Resources

- [Firebase Authentication Docs](https://firebase.google.com/docs/auth)
- [Firestore Security Rules](https://firebase.google.com/docs/firestore/security/get-started)
- [Firebase Console](https://console.firebase.google.com/)

---

**Project**: AgriSense 2.0
**Firebase Project**: agrisense-18fa0
**Last Updated**: January 2025
