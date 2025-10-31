# 🔥 URGENT: Firebase Setup Required

## ⚠️ Error: `auth/configuration-not-found`

This error means **Firebase Authentication is not enabled yet** in your Firebase Console.

## 🚀 Quick Fix (5 minutes):

### Step 1: Go to Firebase Console
1. Open: https://console.firebase.google.com/
2. Select your project: **agrisense-18fa0**

### Step 2: Enable Authentication
1. Click **Build** → **Authentication** (left sidebar)
2. Click **Get Started** button (if first time)

### Step 3: Enable Email/Password
1. Click **Sign-in method** tab
2. Click **Email/Password**
3. Toggle **Enable** to ON
4. Click **Save**

### Step 4: Enable Google Sign-In
1. Still in **Sign-in method** tab
2. Click **Google**
3. Toggle **Enable** to ON
4. Select your **support email** from dropdown
5. Click **Save**

### Step 5: Test Your App
1. Go back to http://localhost:8080
2. Click **Sign In**
3. Try demo accounts or Google sign-in
4. Should work now! 🎉

## 📝 Demo Accounts to Create (Optional)

After enabling auth, you can create demo accounts manually or run:
```powershell
cd scripts
node createDemoUsers.js
```

## ✅ Checklist

- [ ] Firebase Authentication enabled
- [ ] Email/Password sign-in enabled
- [ ] Google sign-in enabled
- [ ] Support email set for Google
- [ ] Tested login on your app

## 🆘 Still Having Issues?

### Check Firebase Config
Your config is in `src/firebase/config.js`:
- Project ID: agrisense-18fa0
- Make sure it matches your Firebase Console project

### Clear Browser Cache
Sometimes browsers cache the error:
```
Ctrl + Shift + Delete → Clear cache
```

### Check Console Logs
Open browser DevTools (F12) and check Console tab for detailed errors.

---

**Once you complete Step 1-4, the error will be gone!** 🚀
