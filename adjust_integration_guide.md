# Step-by-Step Adjust SDK Integration Guide (CIB OneID Client SDK)

This step-by-step guide explains how to integrate and use Adjust tracking in **Android** and **iOS** host applications via the **CIB OneID Client SDK** Kotlin Multiplatform (KMP) library.

---

## Step 1: Understand the Architecture & Zero-Dependency Setup

- **Zero Host App Dependencies**: Host applications depend solely on our KMP artifact (`.aar` for Android and `.xcframework` for iOS). No direct `com.adjust.sdk` Gradle dependencies or CocoaPods/SPM setups are required in the host app.
- **Complete Encapsulation**: Native `com.adjust.sdk.*` (Android) and Objective-C `Adjust` / `ADJ*` (iOS) types are strictly encapsulated inside CIB SDK bridge code. Host apps only use pure Kotlin/Swift models in `com.cib.oneid.sdk.adjust`.
- **Single-Instance Guard**: `AdjustTracker.initialize(...)` includes an internal initialization guard (`isInitialized`) so duplicate initialization calls are safely ignored.
- **Adjust v5 Standard**: Built strictly using modern Adjust SDK v5 APIs (`Adjust.initSdk`, `Adjust.trackEvent`, `AdjustEnvironment.SANDBOX`, `AdjustEnvironment.PRODUCTION`).

---

## Step 2: Add CIB SDK to Host Application

### Android Host App
In `build.gradle.kts` (app module):

```kotlin
dependencies {
    implementation("com.cib.oneid.sdk:ciboneid-sdk-core:1.0.6")
    // OR if using local binary AAR:
    // implementation(files("libs/ciboneid-sdk-core-1.0.6.aar"))
}
```

> [!NOTE]
> **Manifest Merger**: `INTERNET`, `ACCESS_NETWORK_STATE`, and `com.google.android.gms.permission.AD_ID` permissions are automatically merged into your `AndroidManifest.xml`. R8/ProGuard keep rules for Adjust and Play Services are embedded inside the `.aar`.

---

### iOS Host App
In Xcode:
1. Select target -> **General** -> **Frameworks, Libraries, and Embedded Content**.
2. Drag and add `CIBOneIdSDK.xcframework`.
3. Set Embed status to **Embed & Sign**.

> [!NOTE]
> `CIBOneIdSDK.xcframework` includes statically linked `AdjustSdk` and `AdjustSigSdk` framework binaries and bundled privacy manifest (`PrivacyInfo.xcprivacy`).

---

## Step 3: Configure Host App Metadata & Permissions

### iOS Host App (`Info.plist`)

#### 1. App Tracking Transparency (ATT) Description *(Required for IDFA)*
Add `NSUserTrackingUsageDescription` to `Info.plist`:

```xml
<key>NSUserTrackingUsageDescription</key>
<string>This identifier will be used to deliver personalized content and measure advertising effectiveness.</string>
```

#### 2. Custom URL Schemes *(Optional — for Deep Linking)*
If host app supports custom scheme deep links:

```xml
<key>CFBundleURLTypes</key>
<array>
    <dict>
        <key>CFBundleURLName</key>
        <string>com.yourcompany.yourapp</string>
        <key>CFBundleURLSchemes</key>
        <array>
            <string>mycustomscheme</string>
        </array>
    </dict>
</array>
```

> [!IMPORTANT]
> **Privacy Manifest**: The CIB SDK embeds `PrivacyInfo.xcprivacy` directly inside `CIBOneIdSDK.framework`. No privacy keys are required in the host app `Info.plist`.

---

### Android Host App (`strings.xml`)

Permissions are automatically merged by Manifest Merger. Store app tokens and event tokens in `res/values/strings.xml` for clean variant management:

`res/values/strings.xml`:
```xml
<resources>
    <string name="adjust_app_token">a1b2c3d4e5f6</string>
    <string name="adjust_event_purchase">evt456purchase</string>
</resources>
```

---

## Step 4: Initialize `AdjustTracker` on App Startup

### Android (`Application` Class)

```kotlin
package com.example.hostapp

import android.app.Application
import com.cib.oneid.sdk.adjust.*

class HostApplication : Application() {
    override fun onCreate() {
        super.onCreate()

        // 1. Configure Adjust
        val config = AdjustConfig(
            appToken = getString(R.string.adjust_app_token),
            environment = if (BuildConfig.DEBUG) AdjustEnvironment.SANDBOX else AdjustEnvironment.PRODUCTION,
            logLevel = AdjustLogLevel.VERBOSE,
            onAttributionChanged = { attribution ->
                println("Adjust Attribution: network=${attribution.network}, campaign=${attribution.campaign}")
            }
        )

        // 2. Initialize (context is automatically resolved)
        AdjustTracker.initialize(config, context = this)
    }
}
```

---

### iOS (`AppDelegate` in Swift)

```swift
import UIKit
import CIBOneIdSDK

@main
class AppDelegate: UIResponder, UIApplicationDelegate {

    func application(
        _ application: UIApplication,
        didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?
    ) -> Bool {

        // 1. Configure Adjust
        let config = AdjustConfig(
            appToken = "YOUR_IOS_APP_TOKEN",
            environment = .sandbox,
            logLevel = .verbose,
            defaultTracker: nil,
            externalDeviceId: nil,
            isDeferredDeeplinkOpeningEnabled: nil,
            onAttributionChanged: { attribution in
                print("iOS Adjust Attribution: network=\(attribution.network ?? ""), campaign=\(attribution.campaign ?? "")")
            }
        )

        // 2. Initialize
        AdjustTracker.shared.initialize(config: config, context: nil)

        return true
    }
}
```

---

## Step 5: Track Events & Revenue

### 1. Track Simple Event (Event Token Only)

#### Android (Kotlin)
```kotlin
import com.cib.oneid.sdk.adjust.AdjustTracker

// 1-line event tracking
AdjustTracker.trackEvent("abc123eventToken")
```

#### iOS (Swift)
```swift
import CIBOneIdSDK

// 1-line event tracking
AdjustTracker.shared.trackEvent(eventToken: "abc123eventToken")
```

---

### 2. Track Event with Revenue & Parameters

#### Android (Kotlin)
```kotlin
import com.cib.oneid.sdk.adjust.AdjustEvent
import com.cib.oneid.sdk.adjust.AdjustTracker

fun trackInAppPurchase(orderId: String, amount: Double) {
    val purchaseEvent = AdjustEvent(
        eventToken = "purchase123",
        revenue = amount,
        currency = "USD",
        callbackParameters = mapOf("order_id" to orderId),
        partnerParameters = mapOf("user_type" to "premium")
    )

    AdjustTracker.trackEvent(purchaseEvent)
}
```

#### iOS (Swift)
```swift
import CIBOneIdSDK

func trackInAppPurchase(price: Double) {
    let event = AdjustEvent(
        eventToken = "purchase123",
        revenue: price,
        currency = "USD",
        callbackParameters: ["item": "coins_pack_100"],
        partnerParameters: [:]
    )

    AdjustTracker.shared.trackEvent(event: event)
}
```

---

## Step 6: Advanced Features

### Deep Link Processing
```kotlin
// Android
AdjustTracker.processDeeplink("mycustomscheme://path?adjust_tracker=xyz")
```
```swift
// iOS
AdjustTracker.shared.processDeeplink(deeplinkUrl: "mycustomscheme://path?adjust_tracker=xyz")
```

### Push Token Registration
```kotlin
// Android (FCM Token)
AdjustTracker.setPushToken(fcmToken)
```
```swift
// iOS (APNs Token)
AdjustTracker.shared.setPushToken(token: apnsTokenString)
```

### Global Callback & Partner Parameters
```kotlin
// Android / Kotlin
AdjustTracker.addGlobalCallbackParameter("user_id", "USR-100200")
AdjustTracker.addGlobalPartnerParameter("ad_network", "facebook")

// To remove parameters:
AdjustTracker.removeGlobalCallbackParameter("user_id")
AdjustTracker.resetGlobalCallbackParameters()
```

### GDPR Compliance
```kotlin
// Erasure request
AdjustTracker.gdprForgetMe()
```

---

## Step 7: Complete API Reference

### `AdjustTracker` Methods

| Method | Description |
| :--- | :--- |
| `initialize(config: AdjustConfig, context: Any? = null)` | Initializes Adjust SDK singleton once. |
| `isInitialized(): Boolean` | Returns `true` if SDK is initialized. |
| `trackEvent(eventToken: String)` | Tracks an event token using default parameters. |
| `trackEvent(event: AdjustEvent)` | Tracks an event with revenue and custom parameter maps. |
| `setEnabled(enabled: Boolean)` | Dynamically enables or disables tracking. |
| `isEnabled(): Boolean` | Returns current enabled status. |
| `addGlobalCallbackParameter(key, value)` | Adds default callback parameter sent with all events. |
| `removeGlobalCallbackParameter(key)` | Removes default callback parameter. |
| `resetGlobalCallbackParameters()` | Clears all default callback parameters. |
| `addGlobalPartnerParameter(key, value)` | Adds default partner parameter sent with all events. |
| `removeGlobalPartnerParameter(key)` | Removes default partner parameter. |
| `resetGlobalPartnerParameters()` | Clears all default partner parameters. |
| `processDeeplink(deeplinkUrl)` | Processes deep link URL for attribution. |
| `setPushToken(token)` | Registers APNs or FCM push token. |
| `getAdid(): String?` | Returns Adjust Device ID (`adid`). |
| `getAttribution(): AdjustAttribution?` | Returns current user attribution object. |
| `getSdkVersion(): String?` | Returns underlying Adjust SDK version string. |
| `gdprForgetMe()` | Erases user tracking data under GDPR. |

### Data Models

```kotlin
data class AdjustConfig(
    val appToken: String,
    val environment: AdjustEnvironment,
    val logLevel: AdjustLogLevel? = null,
    val defaultTracker: String? = null,
    val externalDeviceId: String? = null,
    val isDeferredDeeplinkOpeningEnabled: Boolean? = null,
    val onAttributionChanged: ((AdjustAttribution) -> Unit)? = null
)

data class AdjustEvent(
    val eventToken: String,
    val revenue: Double? = null,
    val currency: String? = null,
    val callbackParameters: Map<String, String> = emptyMap(),
    val partnerParameters: Map<String, String> = emptyMap()
)

data class AdjustAttribution(
    val trackerToken: String? = null,
    val trackerName: String? = null,
    val network: String? = null,
    val campaign: String? = null,
    val adgroup: String? = null,
    val creative: String? = null,
    val clickLabel: String? = null,
    val costType: String? = null,
    val costAmount: Double? = null,
    val costCurrency: String? = null
)
```

### Enums

```kotlin
enum class AdjustEnvironment { SANDBOX, PRODUCTION }

enum class AdjustLogLevel { VERBOSE, DEBUG, INFO, WARN, ERROR, ASSERT, SUPPRESS }
```
