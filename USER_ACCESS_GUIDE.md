# User-Only Access Implementation Guide

## Overview

Your AgriSense 2.0 now has a dedicated user registration flow and user-only dashboard that provides view-only access to weather data.

## New Pages

### 1. User Registration Page (`/register`)
- **Route**: `/register`
- **Access**: Public (unauthenticated users only)
- **Purpose**: Allow new users to create accounts
- **Features**:
  - Full name, email, password fields
  - Terms and conditions checkbox
  - Automatically assigns "viewer" role
  - Shows account benefits
  - Links to login page for existing users
  - Redirects to user dashboard after registration

### 2. User Dashboard (`/user-dashboard`)
- **Route**: `/user-dashboard`
- **Access**: Authenticated users only
- **Purpose**: Simplified, user-friendly weather monitoring interface
- **Features**:
  - Welcome message with user's name
  - Quick stats cards (locations, avg temp, humidity, rainfall)
  - Location cards with all weather metrics
  - Simple temperature chart
  - Read-only access indicator
  - No edit/delete capabilities

## User Flow

```
Hero Page (/)
    ↓
[Create Free Account] Button
    ↓
Registration Page (/register)
    ↓
User enters details → Account created with "viewer" role
    ↓
Automatically redirected to User Dashboard (/user-dashboard)
    ↓
User can view all weather data (read-only)
```

## Hero Page Updates

### Updated Call-to-Action Buttons

**Primary CTA** (Main Hero Section):
- **"Create Free Account"** → Routes to `/register`
- Prominent teal button with user-add icon
- Designed for new user acquisition

**Secondary CTA** (Main Hero Section):
- **"Sign In"** → Routes to `/login`
- White outlined button
- For returning users

**Bottom CTA Section**:
- Reinforces registration with clear messaging
- Two buttons: "Create Free Account" and "Already have an account? Sign In"

## Routes Configuration

| Route | Component | Access | Role |
|-------|-----------|--------|------|
| `/` | HeroView | Public | None |
| `/register` | UserRegisterView | Guest only | Creates viewer |
| `/login` | LoginView | Guest only | Any role |
| `/user-dashboard` | UserDashboard | Authenticated | Any (optimized for viewer) |
| `/dashboard` | Dashboard | Permission required | Operator+ |
| `/map` | MapView | Permission required | Operator+ |
| `/charts` | Charts | Permission required | Operator+ |

## User vs Admin/Staff Dashboards

### User Dashboard (`/user-dashboard`)
✅ **Accessible to**: All authenticated users
✅ **Features**:
- Simplified interface
- Read-only data display
- Location cards with metrics
- Basic temperature chart
- Mobile-friendly design
- No admin controls

❌ **Cannot**:
- Edit weather data
- Delete locations
- Manage users
- Access admin features

### Staff Dashboard (`/dashboard`)
✅ **Accessible to**: Operator, Manager, Admin roles
✅ **Features**:
- Advanced controls
- Data editing capabilities
- Full analytics
- Export functions
- User management (Admin only)

## Key Differences from Admin Login

| Feature | User Registration | Admin Login |
|---------|------------------|-------------|
| **Page** | `/register` | `/login` |
| **Role Assigned** | Always "viewer" | Based on existing account |
| **Access Level** | View only | Based on role |
| **Redirect** | `/user-dashboard` | `/dashboard` |
| **Purpose** | New user signup | Staff/admin access |
| **Demo Accounts** | No | Yes (4 roles) |

## Using the System

### For New Users (Public)

1. **Visit Hero Page**: http://localhost:8080/
2. **Click "Create Free Account"**
3. **Fill Registration Form**:
   - Full Name
   - Email
   - Password (min 6 characters)
   - Accept Terms
4. **Submit** → Account created automatically as "viewer"
5. **Redirected to User Dashboard**
6. **View weather data** from all locations

### For Existing Users

1. **Visit Hero Page**
2. **Click "Sign In"**
3. **Enter credentials**
4. **Redirected based on role**:
   - Viewer → `/user-dashboard`
   - Operator/Manager/Admin → `/dashboard`

### For Admins/Staff

1. **Visit** `/login` directly
2. **Use demo account** or staff credentials
3. **Access full dashboard** with role-based permissions

## Code Examples

### Check if User Should See User Dashboard

```javascript
import { useAuthStore } from '@/store/authStore'

const authStore = useAuthStore()

// Redirect viewer users to simplified dashboard
if (authStore.userRole === 'viewer') {
  router.push('/user-dashboard')
} else {
  router.push('/dashboard')
}
```

### Customize Navigation Based on User Type

```vue
<template>
  <!-- Show different menu for viewers -->
  <nav v-if="authStore.userRole === 'viewer'">
    <router-link to="/user-dashboard">My Dashboard</router-link>
  </nav>
  
  <!-- Show full menu for staff -->
  <nav v-else>
    <router-link to="/dashboard">Dashboard</router-link>
    <router-link to="/map">Map</router-link>
    <router-link to="/charts">Charts</router-link>
  </nav>
</template>
```

## Firebase Setup for Users

### 1. User Document Structure

When a user registers via `/register`, a document is created in Firestore:

```javascript
// users/{userId}
{
  email: "user@example.com",
  displayName: "John Doe",
  role: "viewer",  // Always viewer for public registration
  createdAt: "2025-10-29T...",
  updatedAt: "2025-10-29T..."
}
```

### 2. Security Rules

Ensure users can read their own profile:

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId} {
      // Users can read their own profile
      allow read: if request.auth.uid == userId;
      
      // Users cannot modify their own role
      allow update: if request.auth.uid == userId 
                    && !request.resource.data.diff(resource.data).affectedKeys().hasAny(['role']);
    }
    
    match /weatherData/{document=**} {
      // All authenticated users can read
      allow read: if request.auth != null;
      
      // Only non-viewer roles can write
      allow write: if request.auth != null && 
        get(/databases/$(database)/documents/users/$(request.auth.uid)).data.role != 'viewer';
    }
  }
}
```

## Customization Options

### Change Default Role for Public Registration

Edit `src/views/UserRegisterView.vue`:

```javascript
await authStore.register(
  formData.email,
  formData.password,
  formData.displayName,
  'viewer' // Change this to your preferred default role
)
```

### Add Email Verification

```javascript
import { sendEmailVerification } from 'firebase/auth'

const handleRegister = async () => {
  const user = await authStore.register(...)
  
  // Send verification email
  await sendEmailVerification(user)
  
  // Show message to check email
  success.value = 'Please check your email to verify your account'
}
```

### Customize User Dashboard

Edit `src/views/UserDashboard.vue`:
- Modify stat cards
- Change chart types
- Add/remove location details
- Customize styling

## Benefits of Separate User Dashboard

1. **✅ Simplified UX**: No confusing admin controls for regular users
2. **✅ Faster Loading**: Only loads necessary data
3. **✅ Mobile Optimized**: Designed for on-the-go access
4. **✅ Clear Permissions**: Users know they have view-only access
5. **✅ Easy Onboarding**: Simple registration process
6. **✅ Scalable**: Can handle many public users without security concerns

## Testing

### Test User Registration

1. Visit: http://localhost:8080/
2. Click "Create Free Account"
3. Fill form with test email
4. Verify redirect to `/user-dashboard`
5. Check Firebase for new user document with "viewer" role
6. Verify no edit buttons appear
7. Test logout and login again

### Test Role Separation

1. Create user via `/register` → Should access `/user-dashboard`
2. Login as admin via `/login` → Should access `/dashboard`
3. Try accessing `/dashboard` as viewer → Should see unauthorized
4. Verify viewer cannot edit data

## Troubleshooting

### User Cannot Access Dashboard After Registration
- Check Firebase Authentication console
- Verify user document created in Firestore
- Check browser console for errors
- Ensure auth listener is initialized

### Registration Fails
- Check Firebase API key in `.env.local`
- Verify Email/Password auth is enabled in Firebase
- Check password meets minimum length (6 chars)
- Check browser console for specific error

### User Sees Admin Features
- Verify user role is "viewer" in Firestore
- Check navigation guards in router
- Clear browser cache/localStorage
- Re-login to refresh auth state

## Next Steps

1. ✅ Set up Firebase project
2. ✅ Configure `.env.local` with credentials
3. ✅ Enable Email/Password auth in Firebase
4. ✅ Set up Firestore security rules
5. ✅ Test user registration flow
6. ✅ Customize user dashboard design
7. ✅ Add email verification (optional)
8. ✅ Set up password reset (optional)
9. ✅ Add user profile editing (optional)
10. ✅ Deploy to production

---

**Your AgriSense 2.0 now has:**
- 🎯 Separate user registration for public access
- 👥 Dedicated user dashboard with view-only access
- 🔒 Secure role-based access control
- 📱 Mobile-friendly user interface
- ⚡ Fast, streamlined user experience
