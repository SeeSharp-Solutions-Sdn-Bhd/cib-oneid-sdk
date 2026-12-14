# CIB OneID Client SDK

A Kotlin Multiplatform (KMP) identity and authentication client SDK supporting **Android** (API 26+), **iOS** (iOS 16+), and **Web** (JS IR). Built according to the CIB OneID Client API specification (`/api/client/*`).

---

## Capabilities & Feature Set

- **Host App Configuration**: Automatic loading of tenant credentials (`tenantId`, `appId`, `clientId`, `clientSecret`) from host application `strings.xml` (Android) or `Info.plist` (iOS).
- **SDK Configuration**: Dynamic retrieval of tenant identity and social authentication provider configuration (Google, Apple, Facebook) via `GET /api/client/auth/sdk/config` (no authorization required).
- **Email Authentication**: Email registration, login, and password reset via `/api/client/auth/register/email`, `/api/client/auth/login/email`, and `/api/client/auth/password/forgot`.
- **Phone Number OTP**: Two-step OTP registration and login flows via `/api/client/auth/register/phone/*` and `/api/client/auth/login/phone/*`.
- **Session Lifecycle & RTR**: Thread-safe silent token refresh via `/api/client/auth/refreshtoken`.
- **Hardware-Backed Secure Token Storage**:
  - **Android**: `EncryptedSharedPreferences` with `MasterKeys.AES256_GCM_SPEC` (Android 8.0+ / API 26+).
  - **iOS**: Apple Keychain Services (`kSecClassGenericPassword` with `kSecAttrAccessibleAfterFirstUnlockThisDeviceOnly`).
- **Adjust SDK Embedded Tracking (Zero Host Dependency)**:
  - Adjust SDK is bundled and exported directly within the SDK; host apps require zero external Adjust dependencies.
  - Automatic initialization on `CIBOneIdClient()` creation, First Session Delay control, Push Token Install & Uninstall tracking, and custom event dispatching.

---

## Target Platforms & Minimum Requirements

| Platform | Minimum Version | Secure Storage Backend | Language / Tooling | Configuration Source |
| :--- | :--- | :--- | :--- | :--- |
| **Android** | Android 8.0 (API 26+) | `EncryptedSharedPreferences` | Kotlin 1.9+ / Java 17 | `res/values/strings.xml` |
| **iOS** | iOS 16.0+ | Apple Keychain Services | Swift 5.9+ / Swift 6 | `Info.plist` |
| **Web** | JS (IR) | In-Memory / Web Storage | Kotlin/JS | JS / Environment |

---

## Host Configuration Setup

### Android (`res/values/strings.xml`)
```xml
<resources>
    <string name="cib_tenant_id">your-tenant-id</string>
    <string name="cib_app_id">app_android_v1</string>
    <string name="cib_client_id">cib_client_id</string>
    <string name="cib_client_secret">your-client-secret</string>

    <!-- Adjust Tracking (Zero Host Dependency) -->
    <string name="adjust_app_token">{YOUR_ADJUST_APP_TOKEN}</string>
    <string name="adjust_environment">sandbox</string> <!-- or production -->
    <string name="adjust_first_session_delay_enabled">true</string>
</resources>
```

### iOS (`Info.plist`)
```xml
<key>CIBTenantID</key>
<string>your-tenant-id</string>
<key>CIBAppID</key>
<string>app_ios_v1</string>
<key>CIBClientID</key>
<string>cib_client_id</string>
<key>CIBClientSecret</key>
<string>your-client-secret</string>

<!-- Adjust Tracking (Zero Host Dependency) -->
<key>AdjustAppToken</key>
<string>{YOUR_ADJUST_APP_TOKEN}</string>
<key>AdjustEnvironment</key>
<string>sandbox</string>
<key>AdjustFirstSessionDelayEnabled</key>
<string>true</string>
```

---

## SDK Initialization

### Android (Kotlin)
```kotlin
import com.cib.oneid.sdk.CIBOneIdClient
import com.cib.oneid.sdk.network.loadPlatformConfig
import com.cib.oneid.sdk.storage.PlatformTokenStore

val config = loadPlatformConfig(context) // Reads strings.xml
val tokenStore = PlatformTokenStore(context = applicationContext)
val cibClient = CIBOneIdClient(config = config, tokenStore = tokenStore)
```

### iOS (Swift)
```swift
import CIBOneIdSDK

let config = CIBPlatformConfigKt.loadPlatformConfig(context: nil) // Reads Info.plist
let tokenStore = PlatformTokenStore(context: nil)
let cibClient = CIBOneIdClient(config = config, tokenStore = tokenStore, customHttpClient: nil)
```

---

## Core Usage Examples

### 1. Email & Password Authentication

```kotlin
// Register with email
cibClient.registerWithEmail(email = "test@mail.com", password = "abc123456")

// Login with email
cibClient.loginWithEmail(email = "test@mail.com", password = "abc123456")

// Reset password / Forgot password
cibClient.resetPassword(email = "test@mail.com")
// or
cibClient.forgotPassword(email = "test@mail.com")
```

### 2. Phone OTP Flow

```kotlin
// Client Phone Registration OTP
cibClient.requestRegisterPhoneOtp(phoneNumber = "+60168361127")
cibClient.verifyRegisterPhoneOtp(phoneNumber = "+60168361127", otp = "171473")

// Client Phone Login OTP
cibClient.requestLoginPhoneOtp(phoneNumber = "+60168361127")
cibClient.verifyLoginPhoneOtp(phoneNumber = "+60168361127", otp = "201667")
```

### 3. Client Refresh Token Flow

```kotlin
// Refresh session token using stored refresh token
cibClient.refreshToken()

// Or refresh using explicit refresh token
cibClient.refreshToken(refreshToken = "rf_01a18be398..")
```

### 4. Logout & Account Lifecycle

```kotlin
// Logout and revoke active sessions (clears local tokens on success)
cibClient.logout()

// Or logout with explicit access token
cibClient.logout(accessToken = "eyJhbGci...")

// Delete account (schedules account for deletion and clears local tokens)
cibClient.deleteAccount()

// Restore deleted account
cibClient.restoreAccount(email = "test@mail.com")

// Or restore using request object
cibClient.restoreAccount(RestoreAccountRequest(email = "test@mail.com"))
```

### 5. Social Logins (Google, Facebook, Apple)

`loginWithGoogle`, `loginWithFacebook`, and `loginWithApple` automatically:
1. Resolve provider IDs and keys from `SdkConfigCache` (populated via `getSdkConfig()`).
2. Complete authentication and validate the response via `validateGoogleLoginResponse`, `validateFacebookLoginResponse`, or `validateAppleLoginResponse`.
3. Save tokens into `TokenStore` and return the `accessToken`, `refreshToken`, and user profile directly.

```kotlin
// Google Sign-In (Android & iOS launcher or auto-detected)
val googleResult = cibClient.loginWithGoogle()
when (googleResult) {
    is CIBResult.Success -> {
        val accessToken = googleResult.data.accessToken ?: googleResult.data.tokens?.accessToken
        println("Google Access Token: $accessToken")
    }
    is CIBResult.Failure -> println("Error: ${googleResult.error.message}")
}

// Facebook Sign-In
val fbResult = cibClient.loginWithFacebook()
when (fbResult) {
    is CIBResult.Success -> {
        val accessToken = fbResult.data.accessToken ?: fbResult.data.tokens?.accessToken
        println("Facebook Access Token: $accessToken")
    }
    is CIBResult.Failure -> println("Error: ${fbResult.error.message}")
}

// Sign in with Apple (authorization code & optional ID token)
val appleResult = cibClient.loginWithApple(code = "auth_code_here", idToken = "id_token_here")
when (appleResult) {
    is CIBResult.Success -> {
        val accessToken = appleResult.data.accessToken ?: appleResult.data.tokens?.accessToken
        println("Apple Access Token: $accessToken")
    }
    is CIBResult.Failure -> println("Error: ${appleResult.error.message}")
}
```

### 6. Direct Social Token Validation

If your app manages the third-party native SDKs independently, validate credentials directly to receive session tokens:

```kotlin
// Google
val googleTokens = cibClient.validateGoogleLoginResponse(token = "google_id_token")

// Apple
val appleTokens = cibClient.validateAppleLoginResponse(authorizationCode = "apple_auth_code")

// Facebook
val fbTokens = cibClient.validateFacebookLoginResponse(token = "facebook_user_token")
```

### 7. Fetch SDK Configuration (`getSdkConfig`)

Fetches tenant authentication and social provider configuration (`GET /api/client/auth/sdk/config`). Requires client headers and no user authorization.

Successful responses are cached automatically in `SdkConfigCache`. Subsequent social logins immediately use the cached client IDs and app IDs without requiring manual configuration.

```kotlin
when (val result = cibClient.getSdkConfig()) {
    is CIBResult.Success -> {
        val config = result.data
        println("SDK Config loaded for tenant: ${config.tenantId}")
    }
    is CIBResult.Failure -> println("Failed: ${result.error.message}")
}

// Access cached configuration or clear manually if needed:
val cached = cibClient.cachedSdkConfig
cibClient.clearSdkConfigCache()
```

---

### 8. Adjust Attribution & Analytics Tracking

Adjust SDK is included directly in `CIBOneIdSDK`. The host application requires **no external Adjust dependencies**.

```kotlin
import com.cib.oneid.sdk.adjust.CIBAdjustEvent

// 1. Enable / End First Session Delay
cibClient.enableFirstSessionDelay()
cibClient.endFirstSessionDelay()

// 2. Install & Uninstall Tracking via Push Notification Token (FCM/APNs)
cibClient.setPushToken("device_push_token_here")

// 3. Send Event Information
cibClient.trackAdjustEvent("event_token_abc")

// Event with revenue and custom parameters
val event = CIBAdjustEvent.Builder("event_token_abc")
    .setRevenue(19.90, "MYR")
    .setDeduplicationId("order_12345")
    .addCallbackParameter("tier", "gold")
    .addPartnerParameter("campaign_id", "promo_2026")
    .build()

cibClient.trackAdjustEvent(event)
```
