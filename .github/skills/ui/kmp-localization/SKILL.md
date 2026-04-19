---
name: kmp-localization
description: Internationalization with `compose-resources` — string qualifiers, ICU plurals, RTL layout, per-locale fallbacks, and runtime locale switching. Use when shipping to multiple markets.
---

# KMP Localization

## Instructions

Localization in Compose Multiplatform piggybacks on the `compose-resources` plugin. One `strings.xml` per language; the plugin loads the right one based on the platform locale.

### 1. Directory structure

```
shared/src/commonMain/composeResources/
├── values/strings.xml          # default (English)
├── values-es/strings.xml       # Spanish
├── values-es-rMX/strings.xml   # Spanish (Mexico) overrides
├── values-ar/strings.xml       # Arabic — triggers RTL
├── values-ja/strings.xml       # Japanese
└── values-pt-rBR/strings.xml   # Portuguese (Brazil)
```

Region qualifiers use `-r<REGION>` (Android convention). The plugin maps locales per platform at build time.

### 2. ICU plurals and positional args

```xml
<!-- values/strings.xml -->
<resources>
    <string name="welcome">Welcome, %1$s. You have %2$d new messages.</string>
    <plurals name="cart_items">
        <item quantity="zero">No items in cart</item>
        <item quantity="one">%d item in cart</item>
        <item quantity="other">%d items in cart</item>
    </plurals>
</resources>
```

```kotlin
Text(stringResource(Res.string.welcome, user.name, messageCount))
Text(pluralStringResource(Res.plurals.cart_items, count, count))
```

Never concatenate translated fragments. Always use positional arguments; word order differs between languages.

### 3. Right-to-left

Arabic/Hebrew/Persian flip layout automatically when the locale is RTL. Make sure your layout uses **start/end** instead of **left/right**:

```kotlin
Row {
    Icon(Icons.AutoMirrored.Filled.ArrowForward, null)   // auto-mirrored variant
    Spacer(Modifier.width(8.dp))
    Text(stringResource(Res.string.next))
}

// Good padding — respects RTL
Modifier.padding(start = 16.dp, end = 8.dp)
// Bad — ignores RTL
Modifier.padding(PaddingValues(left = 16.dp, right = 8.dp))
```

Use `Icons.AutoMirrored.*` for chevrons, back/forward arrows. Leave non-directional icons (add, delete) as-is.

### 4. Force a layout direction (preview / testing)

```kotlin
CompositionLocalProvider(LocalLayoutDirection provides LayoutDirection.Rtl) {
    App()
}
```

### 5. Runtime locale switching

The platform locale drives resource selection. To let users switch in-app:

```kotlin
// commonMain
interface LocaleController {
    fun setLocale(tag: String) // e.g. "es-MX"
    val current: StateFlow<String>
}
```

```kotlin
// androidMain
class AndroidLocaleController(private val context: Context) : LocaleController {
    override fun setLocale(tag: String) {
        AppCompatDelegate.setApplicationLocales(LocaleListCompat.forLanguageTags(tag))
    }
    // observe via Configuration
}
```

```kotlin
// iosMain
class IosLocaleController : LocaleController {
    override fun setLocale(tag: String) {
        NSUserDefaults.standardUserDefaults.setObject(listOf(tag), "AppleLanguages")
        // Changes take effect next app launch; optionally rebuild the Compose view controller.
    }
}
```

Compose MP 1.7+ re-reads resources when `AppCompatDelegate.setApplicationLocales` changes on Android. On iOS, either relaunch the Compose view controller or swap the root composable with a key bound to the selected tag.

### 6. Numbers, dates, currency

Use `kotlinx-datetime` for dates in `commonMain`, then format per-locale on the platform:

```kotlin
expect fun formatCurrency(amount: Double, currency: String): String
```

```kotlin
// androidMain
actual fun formatCurrency(amount: Double, currency: String): String =
    java.text.NumberFormat.getCurrencyInstance().apply {
        this.currency = java.util.Currency.getInstance(currency)
    }.format(amount)

// iosMain
actual fun formatCurrency(amount: Double, currency: String): String {
    val f = NSNumberFormatter().apply {
        numberStyle = NSNumberFormatterCurrencyStyle
        currencyCode = currency
    }
    return f.stringFromNumber(NSNumber(amount)) ?: "$amount"
}
```

### 7. Pseudo-localization

Keep a `values-en-rXA/strings.xml` with accented + expanded strings (`[!!! Ŵélçömé !!!]`) to catch clipped layouts during development. Enable with a hidden dev toggle.

## Checklist
- [ ] Strings with variables use positional arguments (`%1$s`, `%2$d`).
- [ ] Plurals use `<plurals>` — never `if (n == 1) "item" else "items"` in code.
- [ ] Layouts use `start`/`end` and `Icons.AutoMirrored.*`.
- [ ] RTL smoke-tested with Arabic or forced `LocalLayoutDirection`.
- [ ] Runtime locale switch exposed through a shared `LocaleController` interface with per-platform `actual`s.
- [ ] Date/number/currency formatting happens at the platform edge, not in `commonMain` with hard-coded separators.
- [ ] Pseudo-localized build verified before release.
