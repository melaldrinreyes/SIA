# Role-Based Access Control (RBAC) Guide

## Overview

Your AgriSense 2.0 project now includes a complete role-based access control system with Firebase authentication and Firestore integration.

## User Roles & Permissions

### Role Hierarchy (Highest to Lowest)

1. **Admin** 👑
   - Full system access
   - Can manage users and their roles
   - Can edit and delete all data
   - Access to all features

2. **Manager** 👔
   - Can view all dashboards and data
   - Can edit weather data
   - Can export reports
   - Cannot manage users or system settings

3. **Operator** 🔧
   - Can view dashboards and maps
   - Can edit weather station data
   - Limited administrative access

4. **Viewer** 👁️
   - Read-only access
   - Can view dashboards, maps, and charts
   - Cannot edit any data

### Permission Matrix

| Feature | Admin | Manager | Operator | Viewer |
|---------|-------|---------|----------|--------|
| View Dashboard | ✅ | ✅ | ✅ | ✅ |
| View Map | ✅ | ✅ | ✅ | ✅ |
| View Charts | ✅ | ✅ | ✅ | ✅ |
| Edit Data | ✅ | ✅ | ✅ | ❌ |
| Delete Data | ✅ | ❌ | ❌ | ❌ |
| Export Data | ✅ | ✅ | ❌ | ❌ |
| Manage Users | ✅ | ❌ | ❌ | ❌ |
| Manage Settings | ✅ | ❌ | ❌ | ❌ |

## Demo Accounts

For testing purposes, use these demo accounts (all with password: `demo123`):

- **Admin**: `admin@agrisense.ph`
- **Manager**: `manager@agrisense.ph`
- **Operator**: `operator@agrisense.ph`
- **Viewer**: `viewer@agrisense.ph`

> Note: You need to create these accounts in Firebase Authentication first.

## File Structure

```
src/
├── store/
│   └── authStore.js          # Auth state management with roles
├── router/
│   ├── index.js              # Routes with guards
│   └── guards.js             # Navigation guards
├── views/
│   ├── LoginView.vue         # Login/Register page
│   ├── UnauthorizedView.vue  # Access denied page
│   └── ...
├── firebase/
│   ├── config.js             # Firebase configuration
│   ├── authService.js        # Authentication methods
│   └── ...
```

## Usage Examples

### In Components (Check Permissions)

```vue
<script setup>
import { useAuthStore } from '@/store/authStore'

const authStore = useAuthStore()
</script>

<template>
  <!-- Show button only to users who can edit -->
  <button v-if="authStore.canEdit">Edit Data</button>

  <!-- Show section only to admins -->
  <div v-if="authStore.isAdmin">
    <h3>Admin Controls</h3>
  </div>

  <!-- Check specific permission -->
  <button v-if="authStore.hasPermission('delete_data')">
    Delete
  </button>

  <!-- Check role level -->
  <div v-if="authStore.hasRole('manager')">
    Manager or higher content
  </div>
</template>
```

### In Router (Protect Routes)

Routes are automatically protected using navigation guards:

```javascript
// Require authentication
{ 
  path: '/dashboard', 
  component: Dashboard,
  beforeEnter: requireAuth  // Must be logged in
}

// Require specific permission
{ 
  path: '/dashboard', 
  component: Dashboard,
  beforeEnter: requirePermission('view_dashboard')
}

// Require specific role or higher
{ 
  path: '/admin', 
  component: AdminPanel,
  beforeEnter: requireRole('admin')
}
```

### In Store Actions

```javascript
// Check permission before action
const deleteLocation = async (id) => {
  if (!authStore.hasPermission('delete_data')) {
    throw new Error('Permission denied')
  }
  // Proceed with deletion
}

// Update user role (admin only)
const promoteUser = async (userId, newRole) => {
  if (!authStore.isAdmin) {
    throw new Error('Only admins can change roles')
  }
  await authStore.updateUserRole(userId, newRole)
}
```

## Setting Up Firebase

### 1. Firestore Database Structure

Create a `users` collection with documents structured like:

```json
{
  "email": "user@example.com",
  "displayName": "John Doe",
  "role": "viewer",  // admin, manager, operator, or viewer
  "createdAt": "2025-10-29T...",
  "updatedAt": "2025-10-29T..."
}
```

### 2. Firestore Security Rules

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    
    // Users collection
    match /users/{userId} {
      // Users can read their own profile
      allow read: if request.auth.uid == userId;
      
      // Only admins can write user profiles
      allow write: if get(/databases/$(database)/documents/users/$(request.auth.uid)).data.role == 'admin';
    }
    
    // Weather data collection
    match /weatherData/{document=**} {
      // Everyone can read
      allow read: if request.auth != null;
      
      // Only operator role or higher can write
      allow write: if request.auth != null && 
        get(/databases/$(database)/documents/users/$(request.auth.uid)).data.role in ['admin', 'manager', 'operator'];
    }
  }
}
```

### 3. Create Demo Users

In Firebase Console > Authentication:

1. Add users with emails: `admin@agrisense.ph`, `manager@agrisense.ph`, etc.
2. Set password: `demo123`
3. Get each user's UID
4. In Firestore, create documents in `users` collection:

```
users/
  {uid-1}/
    email: "admin@agrisense.ph"
    displayName: "Admin User"
    role: "admin"
  {uid-2}/
    email: "manager@agrisense.ph"
    displayName: "Manager User"
    role: "manager"
```

## Authentication Flow

1. **User visits app** → Redirected to Hero page
2. **Clicks "Get Started"** → Redirected to Login page
3. **Enters credentials** → Firebase authenticates
4. **Auth store fetches role** → From Firestore `users` collection
5. **Router guards check permissions** → Allow/deny route access
6. **Component renders** → Based on user permissions

## API Reference

### Auth Store Computed Properties

- `isAuthenticated` - Boolean, true if user is logged in
- `userRole` - String, current user's role
- `userName` - String, display name or email
- `userEmail` - String, user's email
- `isAdmin` - Boolean, true if user is admin
- `isManager` - Boolean, true if manager or higher
- `canEdit` - Boolean, true if user can edit data
- `canDelete` - Boolean, true if user can delete data
- `canManageUsers` - Boolean, true if user can manage users

### Auth Store Methods

- `login(email, password)` - Sign in user
- `register(email, password, displayName, role)` - Create new account
- `logout()` - Sign out current user
- `hasPermission(permission)` - Check if user has specific permission
- `hasRole(role)` - Check if user has specific role or higher
- `updateUserRole(userId, newRole)` - Update user's role (admin only)
- `updateUserProfile(updates)` - Update user profile

### Navigation Guards

- `requireAuth` - Require any authenticated user
- `requireRole(role)` - Require specific role or higher
- `requirePermission(permission)` - Require specific permission
- `guestOnly` - Only allow unauthenticated users

## Testing the System

1. **Start the app**: `pnpm run serve`
2. **Visit**: http://localhost:8080/
3. **Click "Get Started"** → Login page
4. **Try demo accounts** → Click role badges to autofill
5. **Login and test**:
   - Admin can access everything
   - Viewer can only view, no edit buttons
   - Unauthorized access shows error page

## Customization

### Add New Permission

1. Edit `src/store/authStore.js`:

```javascript
const PERMISSIONS = {
  admin: [
    // ... existing permissions
    'new_permission'
  ]
}
```

2. Use in component:

```vue
<button v-if="authStore.hasPermission('new_permission')">
  New Feature
</button>
```

### Add New Role

1. Add to ROLES and ROLE_HIERARCHY in `authStore.js`
2. Define permissions in PERMISSIONS object
3. Update Firestore security rules

## Troubleshooting

### "Permission denied" errors
- Check Firestore security rules
- Verify user document exists in `users` collection
- Confirm user has correct role assigned

### Route guards not working
- Ensure auth store is initialized in `main.js`
- Check route configuration in `router/index.js`
- Verify guards are imported correctly

### User role not showing
- Check Firestore user document exists
- Verify role field is correctly spelled
- Check browser console for errors

## Security Best Practices

1. ✅ Always validate permissions on both client AND server
2. ✅ Use Firestore security rules as your primary security layer
3. ✅ Never trust client-side permission checks alone
4. ✅ Store sensitive data only in Firestore with proper rules
5. ✅ Regularly audit user roles and permissions
6. ✅ Use environment variables for Firebase config
7. ✅ Enable Firebase App Check for production

## Next Steps

1. Set up Firebase project and get credentials
2. Update `.env.local` with your Firebase config
3. Create demo users in Firebase Authentication
4. Create corresponding user documents in Firestore
5. Test the role-based system
6. Customize permissions for your needs
7. Deploy with proper security rules

---

**Need Help?** Check the Firebase documentation or contact your administrator.
