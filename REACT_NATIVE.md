# React Native integration — iOS and Android

This guide describes how to wrap the Optikos Prime binary SDK in your application's native module. **This repository does not provide a React Native package or a tested React Native bridge.** The snippets below illustrate the integration contract; module registration and lifecycle handling belong in your app.

**Release availability:** version 2 JSON, saved-result screens, localized content, and explicit-language overloads below require **iOS 0.0.10+** and **Android 0.1.0-beta.7+**. Upgrade both native dependencies and rebuild the app before exposing these methods to JavaScript. Updating this document or JavaScript alone does not add APIs to an older binary. See the [returned-result contract](Documentation/ReturnedResults.md) and [JSON Schema](Documentation/result.schema.json).

Use one app-owned JavaScript interface with separate iOS and Android implementations. This repository distributes the iOS SDK; install Android separately using its [installation guide](https://github.com/optikosprime/OptikosPrimeSDK-Android/blob/main/docs/INSTALLATION.md). The Android [returned-result contract](https://github.com/optikosprime/OptikosPrimeSDK-Android/blob/main/Documentation/ReturnedResults.md) documents the corresponding native APIs.

The iOS native SDK calls are demonstrated in [ObjCSDKExample.m](TestApp/TestApp/ObjCSDKExample.m). Select Swift or Objective-C in the test app to launch the full SDK flow. The sample uses real SDK requests with no network fixtures or device-model overrides. Simulator tests cover app launch and public result/error contracts; full-flow testing requires a supported physical iPhone.

## 1. Install the native dependencies

### iOS

1. Open your React Native app's iOS `.xcworkspace` in Xcode.
2. Add `https://github.com/optikosprime/OptikosPrimeSDK-iOS` under **File → Add Package Dependencies** and select the `OptikosPrimeSDK` library for your application target.
3. Select the binary SDK package version used by your host app. It uses **MediaPipeRuntime from MediaPipe 1.0.1 or later**. Do not select SDK package tag `0.0.1`, which lacks the required dependency wiring.
4. Set the app's deployment target to **iOS 16.6 or later**, or your React Native version's minimum if higher. Reconcile this with your Podfile's deployment target.
5. Compile your app-owned native adapter in the application target that links the SDK. A separately packaged native module needs its own dependency integration; adding a package to the app does not automatically expose its headers to every CocoaPods target.

SwiftPM supplies `MediaPipeCommonGraphLibraries.framework`. Do not also add the full `SwiftTasksVision` product: the Optikos SDK binary already contains the measurement code and its resources.

### Android

Follow the Android installation guide above in the React Native app's Android project, including the SDK's Gradle dependencies and manifest requirements. Use a license issued for your Android application ID and environment; the iOS bundle license and sample-app licenses are not interchangeable. Keep SDK initialization in the Android native layer too. Implement the Android side of the same adapter; installing the iOS package does not supply it.

When distributing an Android App Bundle, keep all SDK translations installed so explicit offline selection works. In the app module:

```kotlin
android {
    bundle { language { enableSplit = false } }
}
```

Do not filter out `en`, `da`, `it`, `nl`, or `sv` using `resourceConfigurations` or equivalent resource filters. See the Android installation guide for the full packaging requirements.

### Expo

For Expo, use a development build containing your native module. Expo Go cannot load arbitrary custom native code. If using prebuild, preserve native configuration through the project's configuration/plugin workflow. See [Expo: adding custom native code](https://docs.expo.dev/workflow/customizing/).

## 2. Configure iOS permissions and licensing

Add these entries to your app's `Info.plist`:

```xml
<key>NSCameraUsageDescription</key>
<string>The camera is used to perform your vision check.</string>
<key>SDKLicenseKey</key>
<string>YOUR_APP_LICENSE</string>
```

Obtain a license for **your app's bundle identifier**. The license included in TestApp is issued for `com.optikosprime.SDKUIKitExample`; keep your application's own identifier and use its corresponding license. Initialize with `OptikosPrimeEnvironmentProduction` for a production license, or `OptikosPrimeEnvironmentDevelopment` for a development license.

`SDKLicenseKey` is an example host-app setting. Your native module reads it and passes it to the SDK; the SDK does not read this key automatically. Keep initialization in the native layer so JavaScript only needs to request a check. The default flow uses a network service, so test with network access.

## 3. Expose a native module

For the New Architecture, follow React Native's [Turbo Native Module guide](https://reactnative.dev/docs/turbo-native-modules-introduction): define the typed specification, configure Codegen, and implement/register the generated platform interfaces. Use the documentation version matching your application. Existing legacy integrations can refer to [iOS Native Modules](https://reactnative.dev/docs/legacy/native-modules-ios); legacy registration snippets are not a complete TurboModule implementation.

The SDK presents its own full-screen UIKit controller, so your module can expose a method rather than a React Native view component. The proposed app-owned interface is:

```typescript
// Illustrative app interface, not an exported SDK JavaScript API or Codegen spec.
export type AssessmentType =
  | 'myopia' | 'hyperopia' | 'astigmatism'
  | 'normal' | 'presbyopia' | 'inconclusive';
export type QuestionnaireResult =
  | 'notAnswered' | 'normal' | 'myopia' | 'hyperopia' | 'astigmatism' | 'presbyopia';
export interface Assessment { type: AssessmentType }
export interface CameraEyeResult {
  myopia: number;
  hyperopia: number;
  astigmatism: number;
  inconclusive: number;
  normal: number;
  unmeasurableRangeMinimum?: number | null;
  unmeasurableRangeMaximum?: number | null;
}
export interface RecordedAnswers {
  hasHeadache?: boolean | null;
  hasEyeStrain?: boolean | null;
  canSeeFar?: boolean | null;
  canSeeNear?: boolean | null;
  isOlderThan43?: boolean | null;
}
// Version 2 payload shape; not a runtime validator or a legacy-record decoder.
export interface VisionCheckResultV2 {
  schemaVersion: 2;
  measurementID: string;
  left: Assessment[];
  right: Assessment[];
  results: Assessment[];
  leftEye: CameraEyeResult;
  rightEye: CameraEyeResult;
  questionnaire?: QuestionnaireResult | null;
  questionnaireVersion?: number | null;
  questionnaireAnswers?: RecordedAnswers | null;
  woreGlassesOrContactLenses?: boolean | null;
}
export interface LocalizedAssessment {
  type: AssessmentType; // stable string code, not a native enum integer
  title: string;
  subtitle: string;
}
// Adapter DTO: convert absent native strings to JS null consistently on both platforms.
export interface LocalizedResultContent {
  title: string;
  message: string;
  recommendation: string | null;
  explanationTitle: string | null;
  explanation: string | null;
  prescriptionWarningTitle: string | null;
  prescriptionWarningMessage: string | null;
  leftEyeTitle: string;
  rightEyeTitle: string;
  assessments: LocalizedAssessment[];
  left: LocalizedAssessment[];
  right: LocalizedAssessment[];
}
export type VisionCheckOutcome =
  | {status: 'completed'; resultJSON: string}
  | {status: 'cancelled'};
export interface OptikosNativeAdapter {
  startVisionCheck(isOlderThan43: boolean): Promise<VisionCheckOutcome>;
  getLocalizedResultContent(resultJSON: string, language: string | null): Promise<LocalizedResultContent>;
  // Resolve after successful presentation, not when the user closes the screen.
  presentSavedResult(resultJSON: string, language: string | null, style: 'standard' | 'red'): Promise<void>;
}
```

These method names and DTOs are an **adapter design**, not SDK JavaScript exports. Implement their marshalling in your module and adapt the contract to the types supported by your React Native Codegen version. `null` language selects the native overload without a language; an empty string is an explicit unsupported language and falls back to English. Reject unsupported style names instead of silently choosing another style.

Keep the original JSON string at the bridge/storage boundary to preserve fields unknown to older JavaScript. Parsing it for display is fine; replacing the stored record with a reconstructed object can drop future fields. Pass the actual age-group answer; TestApp hardcodes `true` only for demonstration.

## 4. Call the iOS native SDK

Use the exported Objective-C header in your native implementation (`.m` or `.mm`, as required by your React Native module):

```objc
#import <OptikosPrimeSDK/OptikosPrimeSDK-Swift.h>
```

The following is a **partial native method body**, not a complete bridge. `licenseKey`, `isOlderThan43`, and the completion handler are supplied by your implementation:

```objc
NSError *error = nil;
BOOL initialized = [OptikosPrimeSDK
    initializeWithLicenseKey:licenseKey
    environment:OptikosPrimeEnvironmentProduction
    error:&error];
if (!initialized) {
    // Reject the pending JavaScript promise with error, then return.
    return;
}

UIViewController *controller = [OptikosPrimeSDK
    visionCheckViewControllerWithIsOlderThan43:isOlderThan43
    error:&error
    completion:^(OptikosPrimeOutcome *outcome) {
        // Dismiss the SDK, then settle the promise using the mapping below.
    }];
if (controller == nil) {
    // Reject the pending JavaScript promise with error, then return.
    return;
}
controller.modalPresentationStyle = UIModalPresentationFullScreen;
// Present controller from your app's active, visible UIViewController.
```

Implement these lifecycle rules in the adapter:

- Dispatch SDK initialization, controller creation, localized-content bridge calls, presentation, and dismissal to the main queue. The iOS bridge is main-actor isolated.
- Locate the visible presenter in the active app scene. Reject if it is unavailable or transitioning; do not assume the root controller is always the presenter.
- Track an active flow. Reject overlapping calls instead of leaving a promise pending. Avoid reinitializing the SDK during an active flow.
- Keep the promise callbacks alive until completion, dismiss the SDK controller, and settle the promise once after dismissal finishes. Clear the active-flow state on every failure and completion path.
- Handle native-module invalidation/React Native reload by cleaning up any presented flow and pending callbacks according to your module's lifecycle.

### Completion mapping

| SDK outcome | Adapter behavior |
|---|---|
| `OptikosPrimeStatusCancelled` | Resolve `{status: 'cancelled'}`. |
| `OptikosPrimeStatusFailed` | Reject with the SDK NSError domain, numeric code, and message. |
| `OptikosPrimeStatusCompleted` | Read the typed `outcome.result` and resolve `{status: 'completed', resultJSON: ...}`. |
| Initialization/controller creation returns an error | Reject immediately; no flow was presented. |

The SDK error domain is `[OptikosPrimeSDK errorDomain]` (`com.optikosprime.sdk`). Unsupported devices return `OptikosPrimeErrorCodeDeviceNotSupported` (1003). Preserve the domain and code so JavaScript can distinguish failures without parsing messages. Adapter-only errors such as `E_BUSY` remain your own conventions.

Call `[outcome.result jsonDataAndReturnError:&error]` and convert the resulting UTF-8 data to an NSString for `resultJSON`. Reject export or conversion errors before settling the promise. If your existing adapter instead returns a dictionary, use `NSJSONSerialization` rather than manually mapping native enums; retain the original JSON string for storage as well. Do not parse the display strings returned by TestApp's `ObjCSDKExample` helper. A result whose aggregated `results` contains only `inconclusive` is still a completed SDK operation.

### Optional camera-support check

After initialization, `[OptikosPrimeSDK getCameraInfoWithCompletion:]` returns `OptikosPrimeCameraInfo` or `NSError`. Use `info.supported` to control whether JavaScript offers a test. This call is optional: the full flow checks automatically before instructions or capture. Both use a one-hour cache under `optikosPrimeCameraInfo`; expired data requires a successful download. Unsupported camera info is a valid response with `supported == NO`, whereas starting a test on that device produces a failed outcome.

## 5. Call your adapter from JavaScript

After implementing and registering your module, a caller could look like this:

```typescript
// `adapter` implements the illustrative OptikosNativeAdapter interface above.
async function runVisionCheck(
  adapter: OptikosNativeAdapter,
  isOlderThan43: boolean,
) {
  try {
    const outcome = await adapter.startVisionCheck(isOlderThan43);
    if (outcome.status === 'cancelled') return;
    // Persist outcome.resultJSON unchanged using your app's storage.
    await adapter.presentSavedResult(outcome.resultJSON, "da-DK", "red");
  } catch (error) {
    // Show a suitable error and allow another attempt.
  }
}
```

Disable the start action while its promise is pending. Both native implementations should expose the same JavaScript completion and error contract. Keep a separate native busy flag until any presented SDK screen is actually dismissed; a resolved presentation promise does not mean the screen has closed.

## 6. Verify in your application

Check successful initialization, invalid licensing, cancellation, repeated taps, and reopening after dismissal. On an iPhone, also verify camera permission granted/denied, measurement and network failures, result delivery, and the questionnaire. Simulator smoke tests do not validate the camera or a complete server-backed measurement.

The Objective-C full-flow convenience API uses default styling and flow options. The saved-result factories additionally expose standard/red presets. For arbitrary Swift configuration/style structs, use an app-owned Swift adapter.


## Result mapping and migration

Use `result.results` for aggregate assessments and `result.left` / `result.right` for each eye. Each iOS native assessment has `type`, `title`, and `subtitle`; Android raw assessments use `title(context)` and `subtitle(context)`. JSON exports only the stable type. Prefer localized-content entries for contextual display strings on either platform. For newly evaluated results, the aggregate removes duplicates and discards inconclusive or normal when a more specific assessment is available. Successfully completed questions set the final per-eye and aggregate assessments using the answers and age, while original camera probabilities remain in `leftEye` and `rightEye`.

`conclusion` is deprecated and omitted from new JSON. Update JavaScript consumers from the coarse `finding` category to specific assessment arrays. Export JSON through `jsonDataAndReturnError:` and pass the UTF-8 string to JavaScript; an existing dictionary-based adapter can decode with `NSJSONSerialization` instead of manually translating integer enum values. `questionnaire` is absent in JSON when no questionnaire was completed; unavailable measurement-range bounds are also omitted. See the [SDK output documentation](README.md#json-export) for a complete payload example.

## 7. Saved-result screens and localized content

Both options require native SDK initialization with the host's valid local license, including after an app restart. They use bundled translations and saved data without camera capture, upload, remote translation, or questionnaire reevaluation. A license without `exp` does not acquire an expiration just because an old result is displayed. Local app/environment/signature/session validation still applies.

### Display the SDK screen from React Native

Implement `presentSavedResult` in the native adapter. Select the language and style explicitly from the JavaScript arguments. For iOS, after checking initialization and resolving a visible presenter on the main queue:

```objc
// Partial adapter method body. Validate styleName before entering this block.
NSData *json = [resultJSON dataUsingEncoding:NSUTF8StringEncoding];
OptikosPrimeResultStyle preset = [styleName isEqualToString:@"red"]
    ? OptikosPrimeResultStyleRed : OptikosPrimeResultStyleStandard;
NSError *error = nil;
UIViewController *controller;
if (language != nil) { // Translate JS null to nil in your adapter.
    controller = [OptikosPrimeSDK savedResultViewControllerWithResultJSON:json
        language:language stylePreset:preset error:&error];
} else {
    controller = [OptikosPrimeSDK savedResultViewControllerWithResultJSON:json
        stylePreset:preset error:&error];
}
if (controller == nil) {
    // Reject with error; clear busy state; return.
    return;
}
controller.modalPresentationStyle = UIModalPresentationFullScreen;
[presenter presentViewController:controller animated:YES completion:^{
    // Resolve the presentation promise here. Keep busy state until dismissal.
}];
```

Finish dismisses this SDK controller. The factory does not expose a dismissal callback to Objective-C. Your adapter must observe actual dismissal through its presentation/lifecycle coordinator before clearing busy state; do not leave a JavaScript promise waiting for a callback that does not exist. If you need a precise Finish callback, a Swift adapter can host `OptikosPrimeResultView(savedResultJSON:language:style:onFinished:)`, dismiss the host, and notify JavaScript. Handle reloads and host-initiated dismissal as well.

On Android, create the SDK view on the UI thread with the current Activity's themed Context:

```kotlin
// Partial adapter method body; dismissSavedScreen/reportFailure belong to the host.
val style = if (styleName == "red") OptikosPrimeStyle.Red else OptikosPrimeStyle.Default
val onFinished = Runnable { dismissSavedScreen() }
val onFailure = OptikosPrimeResultFailureCallback { error ->
    dismissSavedScreen()
    reportFailure(error)
}
val view = if (language != null) {
    OptikosPrimeResultScreens.createView(activity, resultJSON, language, onFinished, onFailure, style)
} else {
    OptikosPrimeResultScreens.createView(activity, resultJSON, onFinished, onFailure, style)
}
// Attach view to your native screen, then resolve the presentation promise.
```

The Android factory returns a `ComposeView`; it does not launch an Activity or dismiss itself. Attach it to a host with lifecycle and saved-state owners, such as an app-owned ComponentActivity/Fragment, and let the callbacks close that host. Do not replace the React Native Activity's content view with it. Catch `OptikosPrimeException` from creation and report later `onFailure` callbacks through your adapter's error/event handling; a promise already resolved for presentation cannot be rejected a second time. Dispose the screen and clear busy state on Finish, Back, invalidation, or failure.

Compose hosts can instead use `OptikosPrimeSavedResults(resultJSON, language, onFinished, onFailure, style)`. Omit the language argument for the existing host-language behavior. The style and language are independent; both standard and red support the same languages.

### Build a React Native result screen with SDK copy

Implement `getLocalizedResultContent` by calling the native content API and mapping the returned object to `LocalizedResultContent` above. Do not return an NSObject or Kotlin object directly to JavaScript.

```objc
NSError *error = nil;
NSData *json = [resultJSON dataUsingEncoding:NSUTF8StringEncoding];
OptikosPrimeResultContent *content = language != nil
    ? [OptikosPrimeSDK localizedResultContentWithResultJSON:json language:language error:&error]
    : [OptikosPrimeSDK localizedResultContentWithResultJSON:json error:&error];
if (content == nil) {
    // Reject with error; return.
    return;
}
// Marshal every property in LocalizedResultContent and resolve that DTO.
```

```kotlin
val content = if (language != null) {
    OptikosPrimeResultScreens.localizedContent(activity, resultJSON, language)
} else {
    OptikosPrimeResultScreens.localizedContent(activity, resultJSON)
}
// Marshal every property in LocalizedResultContent and resolve that DTO.
```

Copy `title`, `message`, both eye labels, and all optional strings using exactly the property names in the DTO. Convert absent strings to `NSNull`/the bridge's null value. Map each entry in `assessments`, `left`, and `right` to `{type, title, subtitle}`. Android's assessment enum `.name` is the stable type code. On iOS map `OptikosPrimeAssessmentTypeMyopia`, `Hyperopia`, `Astigmatism`, `Normal`, `Presbyopia`, and `Inconclusive` to `myopia`, `hyperopia`, `astigmatism`, `normal`, `presbyopia`, and `inconclusive`; **do not send enum integers**. Fail explicitly on an unrecognized native enum instead of mapping it to normal. There is no JSON serializer for the content snapshot in the SDK; this mapping belongs to your adapter.

```typescript
const copy = await adapter.getLocalizedResultContent(savedJSON, selectedLanguage);
// Render copy.title, copy.message, optional warning/recommendation,
// and the contextual assessment arrays in your React Native components.
```

Render optional content only when present. The normal-result `explanation` refers to a red range diagram: show it together with that diagram using the saved range values, or omit both explanation fields. See the [range-selection rule](Documentation/ReturnedResults.md#localized-content-contract). Assessment arrays include all entries; the SDK screen may suppress redundant cards. This content DTO supplies result copy, not an entire screen specification: it does not include Finish text, chart labels, artwork, or layout. Your custom UI owns those; choose the SDK screen if you need its complete translated presentation.

### Language and copy updates

Pass the React Native app's selected language to native; changing a JavaScript i18n setting alone does not change the native app/Context language. Supported base languages are `en`, `da`, `it`, `nl`, and `sv`; regional tags such as `da-DK` and underscore variants such as `da_DK` select the bundled base translation. Unsupported or empty identifiers select English. Use JS `null` to call the no-language overload and follow the host's effective language. On iOS, declare host languages or configure `CFBundleAllowMixedLocalizations` as described in [Localization](README.md#localization).

Explicit language selection is scoped to the content request or saved screen, including its Finish and chart labels. It does not change other screens, app settings, saved JSON, or the language of a newly started camera/questionnaire flow. A separate content request does not change an already displayed SDK screen.

Request fresh content on each presentation and language change. Ignore stale responses if the user changes languages while a request is pending. Content snapshots do not update themselves; reopen a presented native saved screen to apply a new language through this adapter. Store the JSON, not the returned text. Wording fixes apply after the host app ships the updated native SDK; JavaScript-only updates cannot replace the bundled strings.

## 8. JSON compatibility and questionnaire state

The [returned-result contract](Documentation/ReturnedResults.md) and [schema](Documentation/result.schema.json) are authoritative. The TypeScript interface above describes version 2; it is not validation for arbitrary historical JSON. Let the SDK restore older records rather than forcing them into that interface.

- New JSON exports omit unknown optional keys. The decoder accepts missing/null optional values; neither means false. Do not use `Boolean(answer)` or `answer ?? false` for recorded answers. On iOS check a nullable NSNumber before reading `boolValue`.
- Version 2 records include all four answers for a completed questionnaire plus the supplied age flag. Camera-only records can retain age without the four answers. Eyewear is separate capture context.
- A recorded questionnaire assessment other than `notAnswered` indicates completion, even for legacy records without answers. Missing/null/`notAnswered` does not tell you whether questions were unnecessary, skipped, or not offered. The JSON has no separate questionnaire-status/reason field; persist that host context separately if your product needs it.
- A missing `schemaVersion` is legacy version 1. The SDK preserves saved assessments and only reconstructs absent legacy arrays. Version 2 restores the recorded arrays without reevaluating answers. Unknown fields are accepted but not preserved by native decode/re-export, so retain the original string.
- Unsupported versions, unknown assessment codes, and malformed required fields fail. Preserve the record and show an unavailable/update-required state; never substitute normal vision. New optional fields/questions can be additive, but a new assessment code can require an SDK upgrade.

## 9. Android measurement flow and adapter verification

For new measurements, initialize with `OptikosPrimeSDK.initialize(context, licenseKey, OptikosPrimeEnvironment.Production)` (or `Development` for that license). Use `OptikosPrimeContract` with `OptikosPrimeConfiguration(isOlderThan43 = actualAnswer)` to launch the full flow. Register its Activity Result launcher during your native host's creation, before it is started, rather than lazily inside a JavaScript call. An app-owned wrapper Activity can own this lifecycle when the React Native Activity does not implement it. Translate completed/cancelled/failed outcomes to the same JavaScript contract and export the completed result with `result.json()`.

Preserve platform error identity. iOS supplies an NSError domain, numeric code, and message; Android supplies `error.code.name`, `error.code.code`, and a message. Normalize these deliberately in your adapter, keep the native details, and do not classify errors by translated text. Adapter-only errors such as `E_BUSY` remain distinct.

Before shipping the adapter, verify on both platforms:

- Completed/inconclusive results, cancellation, errors, repeated taps, dismissal, reload, and reopening.
- Save raw JSON, restart the app, initialize locally, and show both standard/red saved screens offline.
- Custom content and saved screens in all five languages, regional tags, unsupported tags, and host-language mode. Confirm unrelated host UI stays unchanged.
- Unknown/false answers, legacy records, preserved assessments, malformed/future JSON, and invalid licensing.
- A production native build after upgrading the SDK; these snippets and native SDK tests do not constitute an end-to-end React Native integration test.
