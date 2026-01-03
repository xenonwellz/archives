# Expo Deep Linking Setup

This guide covers the generic setup for Deep Linking (Universal Links for iOS and App Links for Android) in an Expo project using Expo Router.

## 1. Expo Configuration (`app.config.ts`)

Configure your app's scheme and intent filters for deep linking.

```typescript
import { ExpoConfig, ConfigContext } from "expo/config";

export default ({ config }: ConfigContext): ExpoConfig => ({
  ...config,
  scheme: "my-app-scheme", // Used for internal deep linking (e.g., my-app-scheme://path)
  ios: {
    bundleIdentifier: "com.example.myapp",
    associatedDomains: ["applinks:example.com"], // Required for Universal Links
  },
  android: {
    package: "com.example.myapp",
    intentFilters: [
      {
        action: "VIEW",
        autoVerify: true,
        data: [
          {
            scheme: "my-app-scheme",
          },
        ],
        category: ["BROWSABLE", "DEFAULT"],
      },
      {
        action: "VIEW",
        autoVerify: true,
        data: [
          {
            scheme: "https",
            host: "example.com",
            pathPrefix: "/path", // Routes specific to your domain
          },
          {
            scheme: "https",
            host: "www.example.com", // Added the www. prefix
            pathPrefix: "/path", // Routes specific to your domain
          },
        ],
        category: ["BROWSABLE", "DEFAULT"],
      },
    ],
  },
});
```

## 2. Platform-Specific Verification

### iOS (Universal Links)
1. **Apple Developer Portal**: Enable **Associated Domains** in the Identifiers section for your App ID.
2. **Entitlements**: Expo handles this via `associatedDomains` plugin, but ensure your `appleTeamId` is set in `app.config.ts`.
3. **AASA File**: Host an `apple-app-site-association` file at `https://example.com/.well-known/apple-app-site-association`.

### Android (App Links)
1. **Asset Links File**: Host a `assetlinks.json` file at `https://example.com/.well-known/assetlinks.json`.
2. **Verification**: `autoVerify: true` in `app.config.ts` ensures the OS verifies this link on install.

## 3. Handling Links with Expo Router

Expo Router handles deep links automatically based on your file-based routing structure.

### Accessing URL Parameters
Use the `useLocalSearchParams` or `useGlobalSearchParams` hooks in your route files.

```typescript
import { useLocalSearchParams } from 'expo-router';

export default function DetailsScreen() {
  const { id } = useLocalSearchParams();
  // id will be populated from example.com/details/123 or my-app-scheme://details/123
}
```

### Manual Linking Logic
If you need to handle complex linking logic manually:

```typescript
import * as Linking from 'expo-linking';
import { useEffect } from 'react';

export function useLinkingObserver() {
  useEffect(() => {
    const subscription = Linking.addEventListener('url', (event) => {
      console.log('Incoming URL:', event.url);
      // Perform manual routing or action
    });

    return () => subscription.remove();
  }, []);
}
```

## 4. Testing Deep Links

### iOS Simulator
```bash
xcrun simctl openurl booted "my-app-scheme://path/123"
# or for universal links
xcrun simctl openurl booted "https://example.com/path/123"
```

### Android Emulator
```bash
adb shell am start -W -a android.intent.action.VIEW -d "my-app-scheme://path/123" com.example.myapp
```

### Development Client
In an Expo development client, you can also use:
```bash
npx uri-scheme open "my-app-scheme://path/123" --ios
```
