# Welcome to your Expo app 👋

This is an [Expo](https://expo.dev) project created with [`create-expo-app`](https://www.npmjs.com/package/create-expo-app).

## Get started

1. Install dependencies

   ```bash
   npm install
   ```

2. Start the app

   ```bash
   npx expo start
   ```


# LifeLink Frontend

React Native and Expo application for the LifeLink blood bank platform. It provides authentication, donor search, emergency blood requests, blood bank lookup, and profile screens.

## Local setup

### Requirements

- Node.js 18 or newer
- npm
- A running LifeLink backend
- Expo Go, an Android emulator, an iOS simulator, or a web browser

### 1. Install dependencies

```bash
cd -LifeLink-frontend
npm install
```

### 2. Configure the backend URL

Create or update `.env` in this directory:

```env
EXPO_PUBLIC_API_URL=http://localhost:6759/api
```

For Expo Go on a physical device, `localhost` refers to the phone. Replace it with the backend host's LAN IP, for example:

```env
EXPO_PUBLIC_API_URL=http://192.168.1.20:6759/api
```

Restart the Expo process after changing environment variables.

### 3. Start the application

```bash
npm start
```

Useful target commands:

```bash
npm run web
npm run android
npm run ios
npm run lint
```

Open the local URL shown by Expo, or scan the QR code with Expo Go. The backend must be available at the URL configured in `EXPO_PUBLIC_API_URL`.

## Routing

The app uses Expo Router file-based routing. Every `.tsx` file in `app/` becomes a route based on its file name.

| URL | File | Access |
|---|---|---|
| `/` | `app/index.tsx` | Redirects to `/home` with a saved token or `/login` otherwise |
| `/login` | `app/login.tsx` | Public |
| `/register` | `app/register.tsx` | Public |
| `/verify-otp?email=<email>` | `app/verify-otp.tsx` | Registration OTP verification |
| `/forgot-password` | `app/forgot-password.tsx` | Public password recovery |
| `/home` | `app/home.tsx` | Requires a saved token |
| `/search` | `app/search.tsx` | Requires a saved token |
| `/emergencyblood` | `app/emergencyblood.tsx` | Requires a saved token |
| `/createemergencyblood` | `app/createemergencyblood.tsx` | Requires a saved token |
| `/donor` | `app/donor.tsx` | Requires a saved token |
| `/profile` | `app/profile.tsx` | Requires a saved token |

`app/_layout.tsx` defines the root Stack and wraps all screens with `AuthProvider`. Authentication state and the JWT are stored in AsyncStorage by `app/AuthContext.tsx`.

Examples of navigation calls:

```tsx
router.push("/search");
router.replace("/login");
router.push(`/verify-otp?email=${email}`);
```

The `/` and protected screen components use `Redirect` or call `router.replace("/login")` when no token is present.

## API routing

API calls use:

```text
${EXPO_PUBLIC_API_URL}/user/<backend-route>
```

For a local backend, the base is `http://localhost:6759/api`, so for example `http://localhost:6759/api/user/login`.

## Troubleshooting

- **Cannot reach the backend:** verify `EXPO_PUBLIC_API_URL`, backend startup, MongoDB connectivity, and that the device/emulator can access the host.
- **Android emulator:** usually use `http://10.0.2.2:6759/api` instead of `localhost`.
- **Environment changes not applied:** stop Expo and restart it; clear cache with `npx expo start -c` if needed.
- **Metro dependencies changed:** run `npm install` again.
