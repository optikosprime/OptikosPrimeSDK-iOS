# Returned results, saved JSON, and localized presentation

This contract applies to iOS SDK **0.0.10** and later. Upgrade the native SDK binary to use version 2 JSON, saved-result screens, and explicit-language APIs. The JSON schema is [result.schema.json](result.schema.json). Store SDK-exported JSON, not the cloud API response or localized text.

## Completion contract

`OptikosPrimeOutcome` is an Objective-C-compatible NSObject class. `status` is `completed` (0), `cancelled` (1), or `failed` (2). Only completed outcomes have a non-null `result`; only failed outcomes have a non-null `error` (NSError). A completed result can be inconclusive. Completion does not mean normal vision. Swift's `OptikosPrimeCompletion` enum provides the equivalent cases.

`OptikosPrimeResult` is an immutable NSObject class, not an Objective-C struct. Swift and Objective-C receive the same recorded information. JSON export contains the result only, not the outcome wrapper.

| Field | Meaning |
| --- | --- |
| `schemaVersion` | Exported format version, currently 2. Separate from SDK release version. |
| `measurementID` | Measurement identifier; not a localized display string. |
| `leftEye`, `rightEye` | Original camera probabilities and optional measurement ranges, retained after questionnaire evaluation. |
| `left`, `right` | Ordered arrays of recorded final assessments for each eye. |
| `results` | Recorded overall assessment array. For newly evaluated tests, deduplicated union with inconclusive removed when another assessment exists, and normal removed when a finding exists. |
| `questionnaire` | Derived questionnaire assessment. Omitted when not answered; typed API returns `.notAnswered`. |
| `questionnaireAnswers` | Recorded answers, when known. Every individual answer is optional when reading historical records. |
| `questionnaireVersion` | Version of completed questionnaire semantics, currently 1. Absent for legacy or uncompleted questionnaires. |
| `woreGlassesOrContactLenses` | Whether eyewear was worn during capture; absent when unknown. |

Each eye object has numeric `hyperopia`, `myopia`, `astigmatism`, `inconclusive`, and `normal` probabilities, and optional `unmeasurableRangeMinimum` / `unmeasurableRangeMaximum` diopter values. These probabilities are not a prescription. Do not infer that final questionnaire assessments must match the original camera probabilities.

Assessment objects contain only `type`: `myopia`, `hyperopia`, `astigmatism`, `normal`, `presbyopia`, or `inconclusive`. Their Objective-C enum raw values are 0 through 5 in that order. Questionnaire values are `notAnswered`, `normal`, `myopia`, `hyperopia`, `astigmatism`, `presbyopia` (Objective-C raw values 0 through 5 in that order). JSON uses names, never raw integers.

For a newly completed questionnaire, the SDK stores all four answers and the supplied age flag, evaluates them once, and applies that assessment to both eyes. Camera-only tests retain the supplied age flag but omit the unanswered four questions. `isOlderThan43` describes the host-supplied value at measurement time; the SDK does not ask for a birth date or update it when viewing old results. Eyewear remains a separate capture-context field.

`false` is an explicit answer. Missing or null means unknown, not false. The SDK exports missing optional values by omitting keys. No answers can be recovered from old JSON that saved only the questionnaire assessment.

## JSON example

An inconclusive camera measurement followed by a myopia questionnaire result:

```json
{
  "schemaVersion": 2,
  "measurementID": "example-measurement",
  "leftEye": { "hyperopia": 0, "myopia": 0, "astigmatism": 0, "inconclusive": 1, "normal": 0 },
  "rightEye": { "hyperopia": 0, "myopia": 0, "astigmatism": 0, "inconclusive": 1, "normal": 0 },
  "left": [{ "type": "myopia" }],
  "right": [{ "type": "myopia" }],
  "results": [{ "type": "myopia" }],
  "questionnaire": "myopia",
  "questionnaireVersion": 1,
  "questionnaireAnswers": {
    "hasHeadache": true,
    "hasEyeStrain": false,
    "canSeeFar": false,
    "canSeeNear": true,
    "isOlderThan43": false
  },
  "woreGlassesOrContactLenses": false
}
```

No images, videos, birth date, localized strings, `isNormal`, `isInconclusive`, or deprecated `conclusion` are exported. `isNormal` means the overall array contains exactly one normal assessment. `isInconclusive` means the overall array is empty or contains only inconclusive assessments. Neither means that every eye has the same assessment.

## Save and display in Swift

```swift
let data = try result.jsonData() // persist these bytes
let restored = try OptikosPrimeResult.fromJSON(data)

// Requires SDK initialization with the host's local license.
let screen = try OptikosPrimeResultView(savedResultJSON: data, style: .red) {
    // Dismiss your SwiftUI presentation.
}
let controller = try OptikosPrimeSDKBridge.savedResultViewController(
    resultJSON: data, style: .red
)
// Present controller from your UIKit host; Finish dismisses it.

// Or build your own UI using current SDK translations.
let content = try restored.localizedContent()
titleLabel.text = content.title
messageLabel.text = content.message
```

Swift hosts may pass any `OptikosPrimeStyle`. Saved-result screens show Finish and do not start a camera capture, upload, questionnaire, retry, or assessment evaluation. The existing `init(result:style:...)` is also supported. The new saved-result JSON API accepts SDK-exported JSON; legacy cloud API JSON remains the responsibility of the existing `normalResultJSON` compatibility API.

## Objective-C

Import the generated `OptikosPrimeSDK-Swift.h`. Factories returning objects return nil and fill NSError on failure. Always check the error before presenting.

```objc
NSError *error = nil;
NSData *json = [result jsonDataAndReturnError:&error];
OptikosPrimeResult *restored = [OptikosPrimeResult fromJSON:json error:&error];
OptikosPrimeResultContent *content = [restored localizedContentAndReturnError:&error];
// content.title and content.message are NSString values.

UIViewController *controller = [OptikosPrimeSDK
    savedResultViewControllerWithResultJSON:json
    stylePreset:OptikosPrimeResultStyleRed
    error:&error];
// Present only if controller != nil. Finish dismisses the controller.
```

`OptikosPrimeResultStyleStandard` and `OptikosPrimeResultStyleRed` are the Objective-C presets. Arbitrary Swift style structs are not exposed to Objective-C. The default factory is `savedResultViewControllerWithResultJSON:error:`. A JSON-to-content convenience factory is `localizedResultContentWithResultJSON:error:`.

| Returned object/property | Objective-C representation |
| --- | --- |
| `OptikosPrimeResult` | NSObject subclass with read-only properties |
| `leftEye`, `rightEye` | `OptikosPrimeEyeResult *`, non-null |
| Eye probabilities | `double` |
| Optional range bounds | Nullable `NSNumber *` named `unmeasurableRangeMinimum`, `unmeasurableRangeMaximum` |
| `left`, `right`, `results` | `NSArray<OptikosPrimeAssessment *> *` |
| `schemaVersion` | `NSInteger` |
| `questionnaire` | `OptikosPrimeQuestionResult` enum |
| `questionnaireVersion` | Nullable `NSNumber *` |
| `woreGlassesOrContactLenses` | Nullable `NSNumber *` boolean |
| `questionnaireAnswers` | Nullable `OptikosPrimeRecordedAnswers *` |
| All five recorded answer properties | Nullable `NSNumber *` booleans, using the same JSON property names |
| `OptikosPrimeResultContent` | NSObject subclass with read-only localized properties |
| `OptikosPrimeAssessmentContent` | NSObject subclass with `type`, `title`, `subtitle` |

Check NSNumber for nil before using `boolValue`: messaging nil returns NO and would erase the distinction between unknown and false. Swift uses `Bool?` for recorded answers and eyewear, and `Int?` for questionnaireVersion. `OptikosPrimeQuestionAnswers` remains a Swift struct with required booleans for submitting/evaluating complete answers; the returned historical object is `OptikosPrimeRecordedAnswers`.

## Localized content contract

`localizedContent()` and `localizedResultContent(resultJSON:)` return a fresh `OptikosPrimeResultContent` snapshot:

| Property | Meaning |
| --- | --- |
| `title`, `message` | Overall saved-screen heading and body, including eyewear/questionnaire context |
| `recommendation` | Optional recommendation/disclaimer; display when present |
| `explanationTitle`, `explanation` | Optional normal-result range explanation. The explanation refers to the red range diagram; display it only alongside a corresponding diagram using the saved eye ranges. The SDK screen prefers a complete left-eye range, then a complete right-eye range, otherwise 0–0. |
| `prescriptionWarningTitle`, `prescriptionWarningMessage` | Optional eyewear warning; display when present |
| `leftEyeTitle`, `rightEyeTitle` | Localized eye labels |
| `assessments`, `left`, `right` | Overall and per-eye assessment content, each with stable type and contextual localized title/subtitle |

All assessment entries are returned for custom layouts, even when the SDK screen suppresses a redundant card. The SDK screen may have a different layout; its copy comes from the same selection logic and resources. Plain assessment `title`/`subtitle` remain available but do not include all result context; prefer the content API for custom screens.

The language follows the app's effective language and the SDK's bundled translations, with English fallback. Configure host languages or `CFBundleAllowMixedLocalizations` as described in the main integration guide. No remote translation service is used. Recreate content on presentation or language changes. Do not persist or copy the strings. Updating the app to a newer SDK updates wording for historical results without changing their stored assessments. A content snapshot does not update itself.

Restoring/exporting data requires no initialization. Both presentation methods require local SDK initialization and license validation. The screen also retains its existing session/license gate. No expiration is invented when the license omits `exp`.

### Explicit language for custom UI

Use the overload with `language` to select translations independently of the host app language:

```swift
let content = try restored.localizedContent(language: "da-DK")
let fromJSON = try OptikosPrimeSDKBridge.localizedResultContent(resultJSON: savedJSON, language: "nl")
```

Objective-C:

```objc
OptikosPrimeResultContent *content = [result localizedContentWithLanguage:@"da-DK" error:&error];
OptikosPrimeResultContent *fromJSON = [OptikosPrimeSDK localizedResultContentWithResultJSON:json language:@"nl" error:&error];
```

Language identifiers are BCP-47 tags: `en`, `da`, `it`, `nl`, `sv`, or regional variants such as `da-DK`. Underscore variants such as `da_DK` are also accepted. Regional variants use the matching bundled base language. Unsupported or empty identifiers fall back to English, even when the host app uses another supported language. All strings in the returned snapshot use the requested language, including contextual assessment titles/subtitles, recommendations, explanations, and eye labels.

The overload without `language` retains its existing app/Context-language behavior. Explicit selection is scoped to this call: it does not change app settings, other requests, stored JSON, historical assessments, or the language of SDK-owned screens. It uses local bundled resources and retains local initialization/license checks. No network request is made.

### Explicit language for saved screens

```swift
let screen = try OptikosPrimeResultView(savedResultJSON: savedJSON, language: "da-DK", style: .red)
let controller = try OptikosPrimeSDKBridge.savedResultViewController(resultJSON: savedJSON, language: "nl", stylePreset: .red)
```

```objc
UIViewController *controller = [OptikosPrimeSDK savedResultViewControllerWithResultJSON:json language:@"nl" stylePreset:OptikosPrimeResultStyleRed error:&error];
```

Swift hosts can also use the controller overload with a custom `style`.

The same supported languages, regional matching, and English fallback described above apply. Language selection covers SDK result copy, eye/assessment cards, Finish, and chart labels, for both default and red styles. It remains scoped to the screen throughout rendering; it does not change the host app language or other screens. Existing overloads keep their previous language behavior. Saved JSON and historical assessments are unchanged, and local license validation remains active.

## Compatibility policy

- Records without `schemaVersion` are treated as legacy version 1. Existing saved assessment arrays are preserved. Only absent legacy arrays are reconstructed using the saved questionnaire assessment or camera probabilities. Legacy coarse `conclusion` is not authoritative.
- Version 2 requires `left`, `right`, and `results`. They are restored exactly, including order; the decoder does not reevaluate answers or recompute the overall array. Exporting a restored legacy record produces version 2.
- Adding an optional question is additive. Old records keep its answer unknown. New submission validation can require it without making old saved records unreadable. A changed question meaning must use a new field identifier and questionnaire semantic version.
- Unknown object fields are accepted but not retained on decode/re-encode. Hosts needing lossless archival should keep the original JSON bytes, especially if older apps can read newer records.
- Unsupported schema versions, unknown assessment codes, wrong field types, and missing required fields throw decoding errors. They are never silently converted into normal results. Preserve the original data and show an unavailable/update-required state in the host.
- Existing SDKs can ignore added JSON fields but cannot be retroactively taught future assessment codes. Prefer additive changes; introduce a schema version for incompatible structure changes.
- Text corrections require no JSON migration. Changes to evaluation rules apply to new evaluations only. Do not reinterpret old answers just to display a result.
- Decoding is structural, not authenticity verification. Persist the SDK's original output; modifying assessment arrays can produce inconsistent records. The local SDK license validates SDK access, not the provenance of saved JSON.
