# Expo Apple & Google Authentication Setup

This guide covers the generic setup for Apple and Google authentication in an Expo project, based on the implementation used in this project.

## 1. Dependencies

Install the required packages:

```bash
npx expo install expo-apple-authentication @react-native-google-signin/google-signin
```

## 2. Expo Configuration (`app.config.ts`)

Add the following plugins and configuration to your `app.config.ts`:

```typescript
import { ExpoConfig, ConfigContext } from "expo/config";

export default ({ config }: ConfigContext): ExpoConfig => ({
  ...config,
  plugins: [
    "expo-apple-authentication",
    "@react-native-google-signin/google-signin",
    // ... other plugins
  ],
  ios: {
    bundleIdentifier: "YOUR_BUNDLE_ID",
    usesAppleSignIn: true,
    // Provide your GoogleService-Info.plist for Google Sign-In
    googleServicesFile: "./path/to/GoogleService-Info.plist",
  },
  android: {
    package: "YOUR_PACKAGE_NAME",
    // Provide your google-services.json for Google Sign-In
    googleServicesFile: "./path/to/google-services.json",
  },
});
```

## 3. Generic Auth Service

Create a service to handle token retrieval from both providers.

```typescript
import { appleAuth, appleAuthAndroid } from "@invertase/react-native-apple-authentication";
import { GoogleSignin } from "@react-native-google-signin/google-signin";
import { Platform } from "react-native";

export default class AuthService {
  constructor() {
    GoogleSignin.configure({
      webClientId: Platform.select({
        android: "YOUR_ANDROID_WEB_CLIENT_ID", // From Google Console
        default: undefined,
      }),
    });

    if (Platform.OS === "android") {
      appleAuthAndroid.configure({
        clientId: "YOUR_APPLE_SERVICE_ID",
        redirectUri: "YOUR_APPLE_REDIRECT_URI",
        responseType: appleAuthAndroid.ResponseType.ALL,
        scope: appleAuthAndroid.Scope.ALL,
      });
    }
  }

  public async getGoogleIdToken(): Promise<string | null> {
    try {
      await GoogleSignin.hasPlayServices();
      const response = await GoogleSignin.signIn();
      return response.data?.idToken || null;
    } catch (error) {
      console.error("Google Sign-In Error:", error);
      return null;
    }
  }

  public async getAppleIdToken(): Promise<string | null> {
    try {
      if (Platform.OS === "ios") {
        const response = await appleAuth.performRequest({
          requestedOperation: appleAuth.Operation.LOGIN,
          requestedScopes: [appleAuth.Scope.FULL_NAME, appleAuth.Scope.EMAIL],
        });
        return response.identityToken || null;
      } else {
        const response = await appleAuthAndroid.signIn();
        return response.id_token || null;
      }
    } catch (error) {
      console.error("Apple Sign-In Error:", error);
      return null;
    }
  }

  public async getIdToken(provider: "google" | "apple"): Promise<string | null> {
    return provider === "google" ? this.getGoogleIdToken() : this.getAppleIdToken();
  }
}
```

## 4. Social Auth Hook

A generic hook to manage loading states and trigger the authentication flow.

```typescript
import { useState } from "react";
import AuthService from "./AuthService"; // Adjust path

const authService = new AuthService();

export const useSocialAuth = (onSuccess: (token: string, provider: string) => void) => {
  const [isLoading, setIsLoading] = useState(false);

  const handleAuth = async (provider: "google" | "apple") => {
    try {
      setIsLoading(true);
      const token = await authService.getIdToken(provider);
      
      if (token) {
        onSuccess(token, provider);
      } else {
        // Handle failure (e.g., show toast)
      }
    } finally {
      setIsLoading(false);
    }
  };

  return {
    handleGoogleAuth: () => handleAuth("google"),
    handleAppleAuth: () => handleAuth("apple"),
    isLoading,
  };
};
```
