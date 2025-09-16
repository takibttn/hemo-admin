# Firebase Setup Guide for Hemocare Admin

## Fixing Firestore Permission Issues

You're seeing a "Missing or insufficient permissions" error because your app is successfully connecting to Firebase, but the Firestore security rules are preventing read/write access.

### How to Update Firestore Security Rules

1. Go to the [Firebase Console](https://console.firebase.google.com/)
2. Select your project: `hemocare-db9da`
3. In the left sidebar, click on **Firestore Database**
4. Click on the **Rules** tab
5. Replace the current rules with the following (for development purposes):

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      // Allow read/write access during development
      // IMPORTANT: Change these rules before deploying to production!
      allow read, write: if true;
    }
  }
}
```

6. Click **Publish** to apply the new rules

### Security Warning

The rules above allow anyone to read and write to your Firestore database. This is fine for development, but before deploying to production, you should implement proper authentication and authorization rules.

### Production Rules Example

For production, you might want to use rules like these:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Allow admin users full access
    match /{document=**} {
      allow read, write: if request.auth != null && request.auth.token.admin == true;
    }
    
    // Allow specific collections with more granular permissions
    match /donors/{donorId} {
      allow read: if request.auth != null;
      allow write: if request.auth != null && request.auth.token.admin == true;
    }
    
    // Add more collection-specific rules as needed
  }
}
```

## Testing Firebase Connection

After updating your security rules:

1. Restart your app
2. Navigate to the Firebase Test screen
3. Click "Test Again" to verify the connection

The app should now be able to read and write to Firestore successfully.

## Next Steps

Once Firestore is working properly, you can:

1. Create your database structure
2. Implement authentication (when you're ready to add Firebase Auth back)
3. Set up proper security rules for production

## Troubleshooting

If you continue to have issues:

1. Check that your Firebase project ID in `firebase_options.dart` matches your actual Firebase project
2. Verify that your security rules have been published successfully
3. Check the Firebase Console logs for any errors
4. Make sure your computer's date and time are correct (authentication can fail if they're off)
