# Radio
RBAR3154 Radio

## Firebase Sync Setup

To enable Firebase sync for your radio stations across devices:

1. **Create a Firebase Project:**
   - Go to [Firebase Console](https://console.firebase.google.com/)
   - Click "Add project" and follow the setup steps
   - Enable **Firestore Database** in test mode (for development) or production mode

2. **Get Firebase Config:**
   - In Project Settings > General > Your apps
   - Click "Add app" > Web (</>)
   - Copy the `apiKey`, `projectId`, and `appId` values

3. **Configure Firestore Security Rules:**
   - In Firebase Console, go to Firestore Database > Rules
   - Replace the rules with the content from `firestore.rules`
   - Click "Publish"

4. **Enable Firebase Sync in the App:**
   - Open the app
   - Click "Add a station" to expand the panel
   - Click "☁️ Firebase Sync (optional)"
   - Enter your Firebase API Key, Project ID, and App ID
   - Click "Connect & Sync"

5. **Deploy (Optional):**
   - Install Firebase CLI: `npm install -g firebase-tools`
   - Login: `firebase login`
   - Initialize: `firebase init` (select Firestore and Hosting)
   - Deploy: `firebase deploy`

## Files in this Project
- `index.html` - Main application
- `firestore.rules` - Firestore security rules (allows read/write for demo)
- `firebase.json` - Firebase configuration
- `firestore.indexes.json` - Firestore indexes (empty for now)
- `images/` - Station logos

## Security Note
The current `firestore.rules` allows open read/write access for demo purposes. For production, update the rules to require authentication:

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
      
      match /stations/{stationId} {
        allow read, write: if request.auth != null && request.auth.uid == userId;
      }
    }
  }
}
```
Then implement Firebase Authentication in the app.