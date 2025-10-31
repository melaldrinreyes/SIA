# Google Sign-In Implementation Guide

## ✅ What's Been Added

Your AgriSense 2.0 application now supports **Google Sign-In** as an authentication method alongside traditional email/password login.

## 🎯 Features Implemented

### 1. **Authentication Service** (`src/firebase/authService.js`)
- ✅ `signInWithGoogle()` - Main Google authentication function
- ✅ Error handling for popup blocked/closed scenarios
- ✅ Returns user data and new user status
- ✅ Provides Google OAuth token

### 2. **Auth Store** (`src/store/authStore.js`)
- ✅ `loginWithGoogle(defaultRole)` - Store integration
- ✅ Automatic user profile creation for new Google users
- ✅ Role assignment (defaults to 'viewer')
- ✅ Firestore sync with user profile data
- ✅ Google profile data storage (email, name, photo)

### 3. **UI Components Updated**

#### Login View (`/login`)
- ✅ "Sign in with Google" button with official Google branding
- ✅ "Or continue with" divider
- ✅ Works in both login and register modes
- ✅ Smart redirect based on user role

#### User Registration View (`/register`)
- ✅ "Sign up with Google" button
- ✅ Requires terms acceptance before Google sign-up
- ✅ Always creates viewer accounts
- ✅ Redirects to user dashboard

## 🔧 Firebase Console Setup Required

### Enable Google Authentication:

1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Select project **agrisense-18fa0**
3. Build → Authentication → Sign-in method
4. Click **Google** provider
5. Toggle **Enable** to ON
6. Set **Project support email** (your email)
7. Click **Save**

**That's it!** No additional API keys or OAuth configuration needed - Firebase handles it all.

## 📝 How It Works

### For New Users (First-time Google Sign-In):

```javascript
1. User clicks "Sign in with Google"
2. Google popup opens → User selects account
3. Firebase Authentication creates account
4. App creates Firestore user document:
   {
     email: "user@gmail.com",
     displayName: "User Name",
     photoURL: "https://...",
     role: "viewer",
     provider: "google",
     createdAt: timestamp
   }
5. User redirected to /user-dashboard
```

### For Existing Users (Returning Google Sign-In):

```javascript
1. User clicks "Sign in with Google"
2. Google popup opens → User selects account
3. Firebase authenticates with existing account
4. App loads existing Firestore profile
5. User redirected based on their role:
   - admin/manager/operator → /dashboard
   - viewer → /user-dashboard
```

## 🎨 User Experience

### Login Page Flow:
```
┌─────────────────────────────┐
│  Email/Password Form        │
│  [Email Input]              │
│  [Password Input]           │
│  [Sign In Button]           │
├─────────────────────────────┤
│  Or continue with           │
├─────────────────────────────┤
│  [🔵 Sign in with Google]   │
└─────────────────────────────┘
```

### Registration Page Flow:
```
┌─────────────────────────────┐
│  Email/Password Form        │
│  [Name Input]               │
│  [Email Input]              │
│  [Password Input]           │
│  [☑ Accept Terms]           │
│  [Create Account Button]    │
├─────────────────────────────┤
│  Or sign up with            │
├─────────────────────────────┤
│  [🔵 Sign up with Google]   │
│  (requires terms checkbox)  │
└─────────────────────────────┘
```

## 🔒 Security Features

### Automatic Profile Management:
- ✅ Email verified automatically by Google
- ✅ Display name and photo imported from Google
- ✅ No password to manage (handled by Google)
- ✅ Provider field tracks authentication method

### Role-Based Access Control:
- ✅ New Google users always get 'viewer' role from `/register`
- ✅ Staff accounts still use email/password for control
- ✅ Admins can update Google users' roles in Firestore
- ✅ Role persists across sessions

### Error Handling:
- ✅ Popup blocked detection
- ✅ User cancellation handling
- ✅ Network error recovery
- ✅ Duplicate account prevention

## 🧪 Testing

### Test Google Sign-In:

1. **Start dev server** (if not running):
   ```powershell
   npm run serve
   ```

2. **Enable Google provider in Firebase Console** (see above)

3. **Test on Login page** (http://localhost:8080/login):
   - Click "Sign in with Google"
   - Select your Google account
   - Should redirect based on role

4. **Test on Registration page** (http://localhost:8080/register):
   - Check "Accept terms"
   - Click "Sign up with Google"
   - Select Google account
   - Should create viewer account and redirect to /user-dashboard

5. **Test existing user**:
   - Sign out
   - Sign in with same Google account
   - Should load existing profile

## 📊 Firestore Structure

### User document created by Google Sign-In:

```javascript
users/{uid} {
  email: "user@gmail.com",
  displayName: "John Doe",
  photoURL: "https://lh3.googleusercontent.com/...",
  role: "viewer",
  provider: "google",
  createdAt: "2025-01-28T10:30:00.000Z",
  updatedAt: "2025-01-28T10:30:00.000Z"
}
```

### Email/password user (for comparison):

```javascript
users/{uid} {
  email: "user@example.com",
  displayName: "John Doe",
  photoURL: null,
  role: "viewer",
  provider: undefined,  // or "password"
  createdAt: "2025-01-28T10:30:00.000Z",
  updatedAt: "2025-01-28T10:30:00.000Z"
}
```

## 🎯 Code Examples

### Using Google Sign-In in your components:

```vue
<script setup>
import { useAuthStore } from '@/store/authStore'

const authStore = useAuthStore()

const handleGoogleSignIn = async () => {
  try {
    const result = await authStore.loginWithGoogle('viewer')
    
    if (result.isNewUser) {
      console.log('Welcome new user!')
    } else {
      console.log('Welcome back!')
    }
    
    // User is now authenticated
    console.log('User:', authStore.user)
    console.log('Role:', authStore.userRole)
  } catch (error) {
    console.error('Google sign-in failed:', error.message)
  }
}
</script>

<template>
  <button @click="handleGoogleSignIn">
    Sign in with Google
  </button>
</template>
```

### Checking authentication provider:

```vue
<script setup>
import { useAuthStore } from '@/store/authStore'

const authStore = useAuthStore()

const isGoogleUser = computed(() => {
  return authStore.userProfile?.provider === 'google'
})
</script>

<template>
  <div v-if="isGoogleUser">
    <img :src="authStore.user.photoURL" alt="Profile" />
    <p>Signed in with Google</p>
  </div>
</template>
```

## 🐛 Common Issues & Solutions

### Issue: "Popup blocked by browser"
**Solution:** Browsers block popups by default. User needs to:
1. Allow popups for localhost:8080
2. Click the popup blocked icon in address bar
3. Allow popups and try again

### Issue: "Firebase: Error (auth/popup-closed-by-user)"
**Solution:** User closed the popup before completing sign-in. They should try again and complete the Google account selection.

### Issue: "Unauthorized domain"
**Solution:** In Firebase Console:
1. Authentication → Settings → Authorized domains
2. Add your domain (localhost should be there by default)
3. For production, add your production domain

### Issue: User has different role than expected
**Solution:** 
- New users from `/register` always get 'viewer' role
- To change role, admin must update in Firestore manually
- Or use the admin panel (if implemented)

## 📱 Mobile Considerations

Google Sign-In works on mobile devices with some differences:

- **iOS Safari**: May require user to allow popups
- **Android Chrome**: Works seamlessly
- **In-app browsers**: May have restrictions
- **PWA**: Works perfectly when installed

## 🚀 Production Deployment

Before deploying to production:

1. ✅ Add production domain to Firebase authorized domains
2. ✅ Update privacy policy with Google Sign-In disclosure
3. ✅ Set up proper error logging
4. ✅ Test thoroughly on different devices
5. ✅ Configure OAuth consent screen in Google Cloud Console
6. ✅ Review and publish OAuth app (for public use)

## 📚 Resources

- [Firebase Google Sign-In Docs](https://firebase.google.com/docs/auth/web/google-signin)
- [Google Identity Platform](https://developers.google.com/identity)
- [OAuth 2.0 Overview](https://oauth.net/2/)

---

**Implementation Date:** January 2025  
**Firebase Project:** agrisense-18fa0  
**Supported Platforms:** Web (Desktop & Mobile)
