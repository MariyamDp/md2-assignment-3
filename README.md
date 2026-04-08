# Personal Notes App

A Flutter-based personal notes application with Firebase Authentication, Firestore real-time CRUD, and an Obsidian-inspired dark theme. Built using Clean Architecture with Riverpod state management.

## Project Overview

This app allows users to:
- **Register & Sign In** with email/password via Firebase Auth
- **Create, Read, Update, Delete** notes stored in Firestore
- **Real-time sync** — notes update instantly across devices
- **Offline support** — Firestore persistence enabled for offline access
- **Secure authentication** — JWT tokens stored in Flutter Secure Storage

## Folder Structure

```
lib/
├── core/
│   ├── di/
│   │   └── service_locator.dart       # get_it dependency injection setup
│   ├── router/
│   │   └── app_router.dart            # go_router config with auth guards
│   ├── theme/
│   │   └── app_theme.dart             # Obsidian-inspired dark theme
│   └── utils/
│       └── constants.dart             # Route paths, storage keys, Firestore paths
├── features/
│   ├── auth/
│   │   ├── data/
│   │   │   ├── datasources/
│   │   │   │   └── firebase_auth_datasource.dart   # Firebase Auth SDK calls
│   │   │   └── repositories/
│   │   │       └── auth_repository_impl.dart       # AuthRepository implementation
│   │   ├── domain/
│   │   │   ├── entities/
│   │   │   │   └── app_user.dart                   # User entity
│   │   │   ├── repositories/
│   │   │   │   └── auth_repository.dart            # Abstract auth interface
│   │   │   └── usecases/
│   │   │       └── auth_usecases.dart              # SignIn, Register, SignOut, etc.
│   │   └── presentation/
│   │       ├── providers/
│   │       │   └── auth_providers.dart             # Riverpod auth providers
│   │       └── screens/
│   │           ├── login_screen.dart               # Login with email/password
│   │           ├── register_screen.dart            # Registration screen
│   │           ├── forgot_password_screen.dart     # Password reset via email
│   │           └── splash_screen.dart              # Animated splash screen
│   └── notes/
│       ├── data/
│       │   ├── datasources/
│       │   │   └── firestore_notes_datasource.dart # Firestore SDK calls
│       │   └── repositories/
│       │       └── notes_repository_impl.dart      # NotesRepository implementation
│       ├── domain/
│       │   ├── entities/
│       │   │   └── note.dart                       # Note entity
│       │   ├── repositories/
│       │   │   └── notes_repository.dart           # Abstract notes interface
│       │   └── usecases/
│       │       └── notes_usecases.dart             # CRUD use cases
│       └── presentation/
│           ├── providers/
│           │   └── notes_providers.dart            # Riverpod notes providers
│           ├── screens/
│           │   ├── home_screen.dart                # Notes list with FAB
│           │   ├── note_detail_screen.dart         # Note editor
│           │   └── profile_screen.dart             # User profile + logout
│           └── widgets/
│               ├── note_card.dart                  # Frosted-glass note card
│               └── common_widgets.dart             # AppTextField, PrimaryButton, LoadingOverlay
└── main.dart                                       # App entry point, Firebase init
```

### Architecture Layers

| Layer | Purpose | Example |
|---|---|---|
| **Domain** | Business logic, entities, interfaces | `AuthRepository` (abstract), `Note` entity |
| **Data** | Implementation, Firebase SDK calls | `AuthRepositoryImpl`, `FirestoreNotesDataSource` |
| **Presentation** | UI, state management, screens | `LoginScreen`, `AuthNotifier` |

**Key principle:** No Firebase SDK imports in the presentation layer. All Firebase calls go through the data layer, accessed via abstract interfaces defined in the domain layer.

## Auth Flow

```
Register/Login → FirebaseAuth → JWT stored in SecureStorage
                                      ↓
                          authStateChanges() stream
                                      ↓
                          go_router guard evaluates
                          ↙                    ↘
               authenticated             unauthenticated
               → /home                   → /login
```

### Remember Me Logic
- When **ON**: user stays signed in across app restarts
- When **OFF**: `FirebaseAuth.signOut()` is called on cold start before `authStateChanges` emits

### Error Handling

All `FirebaseAuthException` codes are mapped to user-friendly messages:

| Error Code | User Message |
|---|---|
| `user-not-found` | No account found with this email. |
| `wrong-password` | Incorrect password. Please try again. |
| `email-already-in-use` | This email is already registered. |
| `weak-password` | Password must be at least 6 characters. |
| `too-many-requests` | Too many attempts. Please wait and try again. |
| `network-request-failed` | No internet connection. |
| `invalid-email` | Please enter a valid email address. |
| `invalid-credential` | Invalid credentials. Please try again. |

## Firestore Security Rules

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId}/notes/{noteId} {
      allow read, write: if request.auth != null
                         && request.auth.uid == userId;
    }
  }
}
```

**Explanation:**
- Each user's notes are stored under `users/{userId}/notes/{noteId}`
- The rule requires the request to be authenticated (`request.auth != null`)
- The authenticated user's UID must match the `{userId}` path segment
- This ensures users can only access their own notes
- No other Firestore paths are open — all other reads/writes are denied by default

## How to Run

### Prerequisites
- Flutter SDK >= 3.0.0
- Firebase project with Authentication and Firestore enabled
- Firebase CLI (for deploying security rules)

### Setup Steps

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd personal_notes_app
   ```

2. **Add Firebase configuration**
   - **Android:** Place `google-services.json` in `android/app/`
   - **iOS:** Place `GoogleService-Info.plist` in `ios/Runner/`
   - These files are excluded from the repo via `.gitignore`

3. **Install dependencies**
   ```bash
   flutter pub get
   ```

4. **Deploy Firestore rules**
   ```bash
   firebase deploy --only firestore:rules
   ```

5. **Run the app**
   ```bash
   flutter run
   ```

### Firebase Console Setup
1. Enable **Email/Password** authentication in Firebase Console → Authentication → Sign-in method
2. Create a **Firestore Database** in Firebase Console → Firestore Database
3. Apply the security rules from `firestore.rules`

## google-services.json

The `google-services.json` (Android) and `GoogleService-Info.plist` (iOS) files are **not included** in this repository for security reasons. They should be shared separately (e.g., via Canvas or secure file sharing).

## Dependencies

| Package | Version | Purpose |
|---|---|---|
| `firebase_core` | ^3.13.0 | Firebase initialization |
| `firebase_auth` | ^5.5.3 | Email/password authentication |
| `cloud_firestore` | ^5.6.7 | Real-time database for notes |
| `flutter_secure_storage` | ^9.2.4 | Secure JWT token storage |
| `go_router` | ^15.1.3 | Declarative routing with guards |
| `flutter_riverpod` | ^2.6.1 | State management |
| `get_it` | ^8.0.3 | Service locator / dependency injection |
| `equatable` | ^2.0.7 | Value equality for entities |
| `google_fonts` | ^6.2.1 | JetBrains Mono font for notes |
| `intl` | ^0.20.2 | Date formatting |

## Routes

| Route | Screen | Auth Required |
|---|---|---|
| `/splash` | SplashScreen | No |
| `/login` | LoginScreen | No |
| `/register` | RegisterScreen | No |
| `/forgot-password` | ForgotPasswordScreen | No |
| `/home` | HomeScreen | Yes |
| `/note/:id` | NoteDetailScreen | Yes |
| `/profile` | ProfileScreen | Yes |
