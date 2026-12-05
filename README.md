# QwikTings

A native Android e-commerce prototype built with **Java**, **XML layouts**, and **Google Firebase**. The app demonstrates account authentication, catalog browsing, a local shopping cart, and order submission, with experimental Google Maps/Places and M-Pesa sandbox integrations.

> **Project status:** Legacy prototype, not a production-ready shopping app. The checked-in build configuration is inconsistent, and checkout contains source-level errors. Payment confirmation and delivery tracking are incomplete. The descriptions below are based on source inspection, not a successful build or end-to-end test.

## Features

| Area | What the source implements | Current limitations |
| --- | --- | --- |
| Accounts | Email/password registration, login, password-reset emails, session reuse, and logout through Firebase Authentication | No profile-editing or email-verification workflow |
| Catalog | Firebase-backed categories and products, remote images, product details, and quantity selection | The product query orders by category ID but does not filter to the selected category |
| Cart | Persistent SQLite cart, quantity badges, line totals, and a grand total | No cart-line removal or quantity editing; cart data is not scoped to the signed-in user |
| Checkout | Address selection and an attempted order write to Firebase Realtime Database | Fragment code needs fixing; the cart is cleared before the write or payment is confirmed |
| Payments | M-Pesa sandbox authentication and STK-push request code | Uses a fixed amount of `10`, not the cart total; no verified payment-to-order completion |
| Orders | Order history filtered by the signed-in email and a line-item detail screen | Displayed status is always “Placed,” regardless of stored status |
| Maps | Device-location and delivery-address route code | Not live courier tracking; legacy Places and unauthenticated web-service requests need work |
| Notifications | A background Realtime Database listener that attempts local notifications | Listens for new requests, not status changes; lacks notification channels and user-specific filtering |

## App flow

1. Launch into `Login_Activity`, or go directly to `Home` if already signed in.
2. Select a category, browse products, and open an item's details.
3. Choose a quantity and add the item to the local cart.
4. Open the cart and select a delivery address to attempt order submission.
5. Continue to the experimental M-Pesa payment screen.
6. Open order history; tap an order for its map view or long-press for line-item details.

This describes the intended navigation implemented in the source; the known issues below prevent a reliable complete purchase flow.

## Technology and build configuration

The project has one Android application module, `:app`, with application ID `com.example.declan.qwiktings`.

| Setting | Checked-in value |
| --- | --- |
| Language / UI | Java / Android XML layouts |
| Minimum Android SDK | 22 — Android 5.1 |
| Compile / target SDK | 28 / 28 |
| Android Build Tools | 28.0.3 |
| Android Gradle Plugin | 3.5.1 |
| Gradle wrapper | 9.7.1 — incompatible with this legacy build |
| Google Services plugin | 4.3.2 |
| App version | 1.0 (`versionCode` 1) |
| AndroidX / Jetifier | Enabled, but migration is incomplete |

Main dependencies include:

- **Backend:** Firebase Authentication and Realtime Database `19.1.0`, FirebaseUI Database `1.2.0`.
- **Maps/location:** Google Play services Maps, Location, and legacy Places `17.0.0`.
- **Storage:** SQLiteAssetHelper `2.0.1` and a packaged SQLite database.
- **Networking/images:** Retrofit `2.3.0`, Scalars converter `2.1.0`, and Picasso `2.5.2`.
- **Payments:** `com.bdhobare:mpesa:0.0.6`.
- **UI:** AndroidX AppCompat, RecyclerView, CardView, Material Components, and third-party input/dialog widgets.

See [app/build.gradle](app/build.gradle) for the full dependency list.

## Repository layout

| Path | Purpose |
| --- | --- |
| `app/src/main/AndroidManifest.xml` | Activities, service, permissions, and Maps key reference |
| `app/src/main/java/com/example/declan/qwiktings/` | Application source; packages described below |
| `app/src/main/res/` | Layouts, menus, drawables, and shared resources |
| `app/src/main/assets/databases/Order_DB.sqlite` | Packaged database used for the local cart |
| `app/src/debug/res/values/google_maps_api.xml` | Debug Maps key configuration |
| `app/src/release/res/values/google_maps_api.xml` | Release Maps key configuration |
| `app/google-services.json` | Firebase Android app configuration |
| `app/app-data.json` | Data/export-style JSON; no runtime importer is implemented |
| `app/src/test/` and `app/src/androidTest/` | Template unit and instrumented tests |
| `build.gradle`, `app/build.gradle`, `gradle/wrapper/` | Build plugins, Android configuration, dependencies, and wrapper |

The architecture is activity-centric: UI, service access, and business logic are largely handled directly in activities.

- `StartActivities`: login, registration, and password reset.
- `BodyActivities`: home, catalog, product details, cart, orders, maps, and payment.
- `Models`: Firebase models, cart lines, shared state, and route parsing.
- `Databases`: SQLite cart access.
- `Remote`: Retrofit client and geocoding/directions interface.
- `Services`: order listener and local notifications.
- `ViewHolder`: RecyclerView holders/adapters and the `Order_Details` activity.
- `Interface`: shared item-click callback.

## Development setup

### 1. Reconcile the build toolchain

Open the repository root as an Android Gradle project in Android Studio. Install Android SDK Platform **28** and Build Tools **28.0.3**, and configure your local SDK path through Android Studio or `local.properties`.

**Do not expect the current Gradle wrapper to sync successfully.** It selects Gradle `9.7.1`, while the project uses Android Gradle Plugin `3.5.1` and legacy build APIs such as `jcenter()`.

A historical recovery baseline is **JDK 8, Gradle 5.4.1, and Android Gradle Plugin 3.5.1**, consistent with the [AGP 3.5 release documentation](https://developer.android.com/build/releases/past-releases/agp-3-5-0-release-notes). This is not a tested fix: legacy repositories, dependencies, and source errors still need attention. Alternatively, modernize the plugin, wrapper, SDKs, dependencies, and source together.

### 2. Configure your own Firebase project

1. Register an Android app with the application ID `com.example.declan.qwiktings`.
2. Place that project's downloaded Android configuration at `app/google-services.json`, replacing the existing configuration for your development environment.
3. Enable **Email/Password** authentication.
4. Create a **Realtime Database** and provide sanitized catalog data compatible with the classes in `Models`.
5. Configure authentication-aware database rules and appropriate query indexes before testing.

The app references the case-sensitive Realtime Database nodes `Category`, `Items`, and `Requests`. Product queries use `menuID`; order-history queries use `email`. These names come from the client source, not a verified live database. The repository does not include deployable Firebase rules or an emulator setup. Client-side email filtering is **not** an authorization boundary; do not use public read/write rules as a shortcut.

### 3. Configure maps and address selection

Supply your own restricted `google_maps_key` in the debug/release resource files listed above. Use an emulator or device with Google Play services and grant location permission when needed.

The source uses legacy Places APIs, and the Retrofit geocoding/directions calls do not supply API keys. Replacing the Maps key alone will not make the full address and route flow work; the integrations require migration and suitable API authentication.

### 4. Keep payment testing isolated

`PayActivity` is explicitly configured for the **M-Pesa sandbox**. Do not use it for real purchases. It contains embedded credential-like constants, a hardcoded request amount, and no verified settlement workflow. Use only your own sandbox configuration; production credentials and payment verification must reside on a trusted backend, not in the Android app.

## Build and test

After resolving the toolchain, dependency, source, and service-configuration issues, the intended Gradle tasks are:

| Task | Windows PowerShell, from the repository root |
| --- | --- |
| Inspect selected toolchain | `.\gradlew.bat --version` |
| Build debug APK | `.\gradlew.bat :app:assembleDebug` |
| Install debug app | `.\gradlew.bat :app:installDebug` |
| Run local unit tests | `.\gradlew.bat :app:testDebugUnitTest` |
| Run instrumented tests | `.\gradlew.bat :app:connectedDebugAndroidTest` |
| Run Android lint | `.\gradlew.bat :app:lintDebug` |

On macOS/Linux, use `./gradlew` instead of `.\gradlew.bat`. Installation and instrumented tests require a connected, authorized Android device or running emulator. Debug APKs are generated under `app/build/outputs/apk/debug/`.

**Validation status:** These tasks were not run for this documentation update. Existing build output does not demonstrate that the current source compiles.

Only template tests are included: an arithmetic assertion and an application-package assertion. The local test lacks a direct `testImplementation` JUnit dependency, and instrumented test imports still use the old support-test namespace despite the AndroidX runner configuration. There is no meaningful automated coverage of shopping or payment flows.

## Known issues and safety notes

- **Checkout compilation:** `Cart.java` calls `FragmentActivity.getSupportFragmentManager()` statically and mixes AndroidX fragments with the platform `PlaceAutocompleteFragment`.
- **Incomplete AndroidX migration:** product-detail XML still references old `android.support.*` widgets.
- **Catalog navigation:** the drawer can open the product list without a category ID, which is dereferenced before a null check.
- **Order integrity:** checkout does not await the Firebase write or payment confirmation before clearing the cart. Payment results do not update the order.
- **Money handling:** totals parse prices as integers and format them as US dollars; decimal prices and a consistent payment currency are not handled.
- **Local persistence:** the cart is shared across accounts, and SQLite writes use string interpolation rather than bound parameters.
- **Location and notifications:** map/location initialization needs lifecycle fixes. The order service is exported, listens to all requests permitted by database rules, and does not create Android notification channels.
- **Configuration security:** review configuration files, data exports, database assets, and client-side credentials before sharing or deploying. Revoke or rotate any real payment secrets embedded in the source. Firebase client configuration and Maps keys do not replace database rules or API restrictions.

These are source-inspection findings, not an exhaustive security audit. This documentation update does not repair the application or change its configuration.

## License

No standalone license file is included. Source files carry all-rights-reserved notices attributed to Kintu Declan Trevor. Do not assume permission to reuse or redistribute the code; obtain permission from the copyright holder.
