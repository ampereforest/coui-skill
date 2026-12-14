# ColorOS 17 Native Android View / XML & System APK Injection Guide

When modifying or extending ColorOS system screens (e.g., Settings, `com.oplus.battery`, `com.android.phone` / `TeleService`), **reuse ColorOS 17's native `com.coui.appcompat.*` XML widgets** directly inside the existing `PreferenceScreen` so patched screens inherit ROM dark mode, COUI curves, section spacing, and localization natively.

---

## 1. Native COUI `PreferenceScreen` Pattern (`com.coui.appcompat.preference.*`)

Extracted directly from ColorOS 17 system APKs (`battery_health_preference.xml`):

```xml
<?xml version="1.0" encoding="utf-8"?>
<androidx.preference.PreferenceScreen
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:title="@string/screen_title">

    <!-- Native COUI informational instruction card -->
    <com.coui.appcompat.preference.COUIPreferenceCategory android:key="info_group">
        <com.coui.appcompat.card.COUICardInstructionPreference
            android:key="instruction_card"
            app:instructionCardType="description" />
    </com.coui.appcompat.preference.COUIPreferenceCategory>

    <!-- Native COUI grouped switch category -->
    <com.coui.appcompat.preference.COUIPreferenceCategory android:key="feature_category">
        <com.coui.appcompat.preference.COUISwitchPreference
            android:key="feature_switch"
            android:title="@string/feature_title"
            android:summary="@string/feature_summary" />
    </com.coui.appcompat.preference.COUIPreferenceCategory>

    <!-- Native COUI footer explanation text underneath the category card -->
    <com.coui.appcompat.preference.COUISpannablePreference
        android:key="feature_footer_note"
        android:layout="@layout/battery_health_content"
        android:selectable="false"
        android:summary="@string/feature_footer_description" />

    <!-- Native COUI navigation / jump row with trailing chevron -->
    <com.coui.appcompat.preference.COUIPreferenceCategory android:key="more_category">
        <com.coui.appcompat.preference.COUIJumpPreference
            android:key="more_jump_pref"
            android:title="@string/more_title"
            android:summary="@string/more_summary" />
    </com.coui.appcompat.preference.COUIPreferenceCategory>

</androidx.preference.PreferenceScreen>
```

### Widget Reference Table

| Class | Role in ColorOS 17 System Settings |
|---|---|
| `com.coui.appcompat.preference.COUIPreferenceCategory` | Renders the white/dark-translucent `24dp` continuous squircle card grouping its child preferences and auto-inserts `0.33dp` internal dividers |
| `com.coui.appcompat.preference.COUISwitchPreference` | Native `44dp × 24dp` COUI animated switch row with whole-row touch & `302` ROM haptic |
| `com.coui.appcompat.preference.COUISpannablePreference` | Non-selectable (`android:selectable="false"`) explanatory footer supporting clickable spans below a category card |
| `com.coui.appcompat.preference.COUIJumpPreference` | Navigation row with right chevron (`>`) and optional trailing status text |
| `com.coui.appcompat.card.COUICardInstructionPreference` | Elevated description/warning banner (`app:instructionCardType="description"`) |
| `com.coui.appcompat.preference.COUIRecommendedPreference` | Footer `"You might be looking for:"` neutral pill suggestions block |

---

## 2. Inline `COUISectionSeekBar` Slider Card Pattern

When toggling a COUI switch reveals an inline segmented slider directly beneath it (such as ColorOS Battery Health's `80% – 100%` Custom Charging Limit picker, `regular_charge_power_level_picker.xml`), bind a custom `Preference` using `CardListSelectedItemLayout` + `COUISectionSeekBar`:

```xml
<?xml version="1.0" encoding="utf-8"?>
<com.oplus.powermanager.fuelgaue.basic.customized.CardListSelectedItemLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:orientation="vertical"
    android:layout_width="fill_parent"
    android:layout_height="wrap_content">

    <LinearLayout
        android:id="@id/seekbar_layout"
        android:layout_gravity="center_horizontal"
        android:orientation="vertical"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:paddingVertical="10.0dip">

        <RelativeLayout
            android:gravity="center_vertical"
            android:orientation="horizontal"
            android:layout_width="fill_parent"
            android:layout_height="wrap_content"
            android:paddingHorizontal="32.0dip">

            <TextView
                android:id="@id/slider_label"
                android:textAppearance="?android:textAppearanceMedium"
                android:textSize="16.0sp"
                android:textFontWeight="500"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:layout_alignParentStart="true"
                android:layout_toStartOf="@id/slider_value"
                android:layout_centerVertical="true"
                android:textDirection="locale"
                android:text="@string/slider_title" />

            <TextView
                android:id="@id/slider_value"
                android:textAppearance="@style/couiTextAppearanceSmallButton"
                android:textSize="12.0sp"
                android:textFontWeight="500"
                android:textColor="?couiColorPrimaryNeutral"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:layout_alignParentEnd="true"
                android:layout_centerVertical="true"
                android:textDirection="locale" />
        </RelativeLayout>

        <LinearLayout
            android:gravity="center_vertical"
            android:layout_gravity="center_horizontal"
            android:orientation="horizontal"
            android:clipChildren="false"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_marginLeft="16.0dip"
            android:layout_marginRight="16.0dip">

            <com.coui.appcompat.seekbar.COUISectionSeekBar
                android:id="@id/custom_section_seek_bar"
                android:layout_width="0.0dip"
                android:layout_height="36.0dip"
                android:layout_marginLeft="16.0dip"
                android:layout_marginRight="16.0dip"
                android:layout_weight="1.0" />
        </LinearLayout>
    </LinearLayout>
</com.oplus.powermanager.fuelgaue.basic.customized.CardListSelectedItemLayout>
```

---

## 3. Native COUI Drop-Down Selector (`COUIMenuPreference` & `COUIPopupListWindow`)

ColorOS 16/17 Settings never uses stock Android `Spinner` or `AlertDialog` radio popups for inline option pickers (such as **Default calling SIM**, **Screen refresh rate → Refresh Rate (`120 Hz` / `90 Hz`)**, or **Color mode**). Instead, it uses **`com.coui.appcompat.preference.COUIMenuPreference`** (or its subclass `com.oplus.settings.feature.display.RefreshRateMenuPreference`), which anchors a floating **`com.coui.appcompat.poplist.COUIPopupListWindow`** card directly to the preference row.

### Exact Component Anatomy & Visual Spec
- **Row Layout (`COUIPreference` base):**
  - Left: Title (`?couiColorPrimaryNeutral`, 16sp Medium) + optional secondary summary.
  - Right: Current selection assignment text (`setAssignment(CharSequence)`, secondary neutral tint `?couiColorSecondNeutral`, 14sp) immediately followed by the up/down double-chevron indicator drawable (kept intact whenever `setJump(...)` is NOT stripped to `null`).
- **Anchored Popup (`COUIPopupListWindow`):**
  - Elevated rounded surface (`20dp` squircle corners, `?couiColorSurfaceTop` / dark elevated `#2C2C2E`, subtle soft drop shadow) anchored to the trailing edge of the clicked preference row.
  - Vertical list of concise option rows (`48dp` min height, `16dp` horizontal padding).
  - Active option displays a trailing accent checkmark (`?couiColorPrimary`) and highlighted label; tapping any entry invokes `Preference.OnPreferenceChangeListener.onPreferenceChange(pref, entryValue)`, updates `setValue(entryValue)` + `setAssignment(displayLabel)`, and dismisses with spring fade-scale motion.

### Native XML + Java/Kotlin Wiring Pattern
```xml
<com.coui.appcompat.preference.COUIMenuPreference
    android:key="refresh_rate_setting"
    android:title="@string/refresh_rate_title"
    app:couiAssignment="@string/refresh_rate_120hz"
    app:couiShowDivider="true" />
```

```kotlin
// Populate entries & values (e.g., 120 Hz / 90 Hz without 60 Hz)
menuPref.entries = arrayOf("120 Hz", "90 Hz")
menuPref.entryValues = arrayOf("120", "90")
menuPref.value = activeHz.toString()
menuPref.assignment = "$activeHz Hz"
menuPref.setOnPreferenceChangeListener { _, newValue ->
    val hz = newValue.toString().toIntOrNull() ?: 120
    applyRefreshRateSetting(hz)
    menuPref.assignment = "$hz Hz"
    true
}
```

### Jetpack Compose Parity Pattern
When building standalone COUI apps in Compose (such as `ONextBox` or custom Settings tools), replicate `COUIMenuPreference` + `COUIPopupListWindow` with:
- A clickable `COUIPreferenceRow` showing trailing `assignment` text (`14.sp`, `onSurfaceVariant`) + `14.dp` double-chevron icon (`Icons.Rounded.UnfoldMore`).
- An anchored `DropdownMenu` styled with `RoundedCornerShape(20.dp)`, `surfaceContainerHigh`, `shadowElevation = 12.dp`, `widthIn(min = 168.dp)`, and `DropdownMenuItem` rows showing a trailing `Check` icon (`primary` tint) for the currently active value.

---

## 4. COUI 17 Input Dialogs & Stacked Capsule Action Bars (`suqi8/coui` + Native `COUIAlertDialogBuilder`)

ColorOS 17 Settings & Camera input prompts (e.g., **Device name**, **Custom device names**) pair a rounded undecorated COUI card input (`COUICardSingleInputView` / `COUIInputView` — Compose parity `InputView` in `suqi8/coui`) with COUI 17's dynamic capsule action bar (`COUIButtonBarLayout` — Compose parity `DialogButtonBar` in `suqi8/coui`).

### Exact Component Anatomy (`suqi8/coui` `InputView.kt` + `DialogButtonBar.kt`)
- **Dialog Panel (`DialogContentLayout` / `COUIAlertDialogBuilder`):**
  - `28dp` continuous squircle panel (`?couiColorSurfaceTop`, dark `#242426` / `#2C2C2E`), centered or bottom-anchored with `16dp` horizontal outer margin, `24dp` title top padding, `18sp` SemiBold centered title (`?couiColorPrimaryNeutral`).
- **Card Input (`COUIInputView` / `InputView`):**
  - Undecorated single-line `15sp` text field (`COUIEditText MODE_BACKGROUND_NO_LINE` — **zero bottom underline, zero harsh stroke**), seated inside a `16dp`–`24dp` squircle card (`?couiColorCardBackground` / `#18FFFFFF` dark surface) with `16dp` horizontal padding.
  - Inline trailing **`×` quick-clear** button (visible only while focused & non-empty) and live **`length/max`** counter (`12sp`, `?couiColorHintNeutral`, flashes `?couiColorError` when hitting `maxCount`).
  - Optional error caption sits **below** the input card (`10sp`, `?couiColorError`, `4dp` top padding) with 217ms fade-in / 283ms fade-out + COUI horizontal error shake.
- **Dynamic Capsule Action Bar (`COUIButtonBarLayout` / `DialogButtonBar`):**
  - Renders three filled capsule buttons (`48dp` height, `Capsule` shape, `16dp` panel edge inset, `8dp` inter-button gap).
  - **Auto-Stack Rule:** stays side-by-side **only** when there are exactly 2 buttons and both labels fit; with **3 buttons** (e.g., `Reset` / `Save` / `Cancel`) or narrow widths, it automatically stacks vertically (`COUIButtonBarLayout.resortButton`).
  - **Recommended Primary Action:** pass `isRecommend = true` (`COUIAlertDialogBuilder.setPositiveButton(text, listener, true)` / `DialogButtonBarAction(recommended = true)`) to promote the primary action (`Save`) to the opaque theme accent capsule (`?couiColorPrimary` fill + white `buttonL` text), keeping secondary/cancel buttons translucent neutral and optional destructive/reset neutral slots distinct.

### Runtime System APK Injection Pattern (R8-Safe, Zero XML Inflation Required)
When injecting a preference row and native COUI input dialog into an R8-obfuscated ColorOS 17 system APK (such as `OplusCamera > Settings > General`):
1. Instantiate `com.coui.appcompat.preference.COUIJumpPreference(context)` and insert it into the target `COUIPreferenceCategory` using `order = anchorPref.order - 5` so it shares the **exact same grouped squircle card** and automatic `0.33dp` divider directly above the anchor row (`About Camera`).
2. Whitelist the synthetic preference key inside the fragment's support-key filter (e.g., `CameraSettingActivityFragment` category pruner) so config-driven pruning never strips the injected row.
3. Open `com.coui.appcompat.dialog.a` (`COUIAlertDialogBuilder`, keeping native `setTitle`, `setPositiveButton(text, listener, true)`, `setNeutralButton`, `setNegativeButton`, `setView`, `show`) so Dark Mode, IME inset lift, COUI spring dismiss, and `COUIButtonBarLayout` stacking work 1:1 natively.

---

## 5. System APK Theme & SELinux Engineering Rules

- **Use ColorOS Theme Tokens, Never Hardcoded Hex in System XMLs:** Reference `?couiColorPrimaryNeutral`, `?couiColorPrimary`, `@style/couiTextAppearanceSmallButton`, and `coui_section_seekbar` dimens so Light, Dark AMOLED, and Wallpaper tinting work automatically.
- **Preserving System APK Platform Signatures / Bind-Mounting:**
  - `system_ext` / `system` APKs like `Battery.apk` or `TeleService.apk` often share `android.uid.system` or `android.uid.phone`. If modifying DEX/XML inside an existing system APK during KernelSU prototyping without full framework test-key re-signing, keep original signatures aligned or test with proper platform signing / framework hook.
- **Avoid Widening `system_app` SELinux Rules Unnecessarily:**
  - When a patched Settings/Battery Preference needs to control a root daemon (such as `lmkd`, `displayfeature`, or `mtb`), persist user state via `Settings.Global.putInt(...)` (already permitted to `android.uid.system`) and observe it from a small root service/watcher rather than exposing restricted `sysfs` or `resetprop` sockets directly to UI domains.
- **Search Index Integration:** ColorOS `PowerSearchIndexablesProvider` / `BaseSearchIndexProvider` caches Settings search entries. Register any newly added preference key there (or provide stable preference keys matching `res/xml/`) so Settings search works cleanly.
