# ColorOS 17 Adaptive Icons, Spring Motion & Localization Rules

---

## 1. Adaptive + ColorOS Flux `<monochrome>` App Icons

ColorOS 17 launchers (such as `OplusLauncher` Flux / Art+ icon themes) tint the `<monochrome>` layer dynamically and apply squircle masks automatically. Never bake outer rounded rectangles into the foreground or monochrome drawables.

### Exact Safe-Zone Vector Geometry (`ONextBox` Pattern)

Use a **`108dp × 108dp`** vector with a **`1500 × 1500`** viewport and wrap all artwork inside a **`translate(250, 250)`** group targeting a `1000 × 1000` inner design canvas. This keeps the visible silhouette comfortably inside Android's `66%` (`72dp`) adaptive safe zone (`250..1250`, i.e., `16.7%..83.3%`):

```xml
<!-- res/mipmap-anydpi/ic_launcher.xml (and ic_launcher_round.xml) -->
<?xml version="1.0" encoding="utf-8"?>
<adaptive-icon xmlns:android="http://schemas.android.com/apk/res/android">
    <background android:drawable="@drawable/ic_launcher_background" />
    <foreground android:drawable="@drawable/ic_launcher_foreground" />
    <monochrome android:drawable="@drawable/ic_launcher_monochrome" />
</adaptive-icon>
```

```xml
<!-- res/drawable/ic_launcher_monochrome.xml -->
<?xml version="1.0" encoding="utf-8"?>
<vector xmlns:android="http://schemas.android.com/apk/res/android"
    android:width="108dp"
    android:height="108dp"
    android:viewportWidth="1500"
    android:viewportHeight="1500">
    <group
        android:translateX="250"
        android:translateY="250">
        <!-- Artwork authored on 0..1000 x 0..1000 coordinate grid -->
        <path
            android:pathData="M500 128 ..."
            android:fillColor="#FFFFFF"
            android:fillType="evenOdd" />
    </group>
</vector>
```

**Checklist for Flux Icons:**
- Keep `<monochrome>` purely single-color (`#FFFFFF`) with `android:fillType="evenOdd"` cutouts rather than opaque black patches (since launchers apply `tint` uniformly to the entire path).
- Keep stroke/cutout thickness wide enough (`>= 11` units on the `1000×1000` grid, `~24`+ preferred) so downscaled home-screen and App Drawer icons remain crisp.

---

## 2. Olivelink Press Motion, Overscroll & Spring Physics (`CouiSpring` + `CouiPressMotion`)

COUI avoids sharp Material ripples (`indication = null`) and instead drives tactile scale + spotlight + rubber-band overscroll using smooth springs (`dampingRatio = 1f - bounce`, `stiffness = (2π / response)²`):

| Interaction | Physics / Constants | Behavior |
|---|---|---|
| **Standard Card / Button Press** (`CouiPressMotion`) | `response = 0.25f` (`0.3f` pills), `bounce = 0f` | Scales down toward `0.85f..0.97f` proportional to view area (`0.94f` with `dampingRatio = 0.70f, stiffness = 600f` for the `40.dp` `AndroidLiquidGlass` circular back button, paired with the exact stock `coui_back_arrow_normal` `22.dp` `1.4.dp`-stroke arrow) |
| **Card / Button Release** | `response = 0.5f`, `bounce = 0.6f` (`0.5f` pills) | Smooth elastic return to `1.0f` preserving interruptible velocity |
| **List Rubber-Band Overscroll** (`CouiOverscrollFactory` / View `EdgeEffect`) | `0.4–0.56 * (1 - \|offset\| / maxStretch)` drag, `SpringOverScroller` RK4 (`kFriction = 37.57`, `kTension = 198.34`, `~500–580ms` rebound), `onAbsorb(v)` `56–116.dp` fling bounce capped at `37.31%` viewport | Compose: native `OverscrollEffect` with `LayoutModifierNode` `placeWithLayer` + `withFrameNanos`. Android View `RecyclerView`/`ListView`/`ScrollView`: `View.OVER_SCROLL_ALWAYS` + custom `EdgeEffect` (`getDistance`, `onPullDistance`, `onAbsorb`, `onRelease`, `draw -> false`) translating child views + ROM haptic `307` (zero stock stretch, zero dead stops) |
| **Thick Capsule Slider** (`COUISeekBar`) | `18.dp` tall (`r = 9.dp`), `#E5E6EA`/`#2C2C2E` track, `#007AFF`/`#1A8CFF` continuous fill wrapping `13.6.dp` `#FFFFFF` circular thumb (`2.2.dp` blue halo + `0x26000000` shadow) | Pixel-exact touch alignment (`trackSidePadding + fraction * trackWidth`), continuous zero-gap active capsule even at `0%`, ROM haptic `308` on step changes while dragging |
| **Switch Toggle** (`CouiSwitchMotion`) | `response = 0.4f`, `bounce = 0.3f` | Thumb moves across `44.dp` track while stretching to `1.3x` width at `p = 0.347` |
| **Switch Drag / Attach** | `response = 0.3f / 0.4f`, `bounce = 0f / 0.2f` | Instant finger tracking (`bounce = 0f`), snappy magnetic attach (`bounce = 0.2f`) |
| **Loading Switch** | `800ms` linear loop | Thumb shrinks to `0f`; `312°` rotating arc renders inside track while disabled |
| **Auto-Hide Liquid Glass Bars (`Echo-Music` Pattern)** | `50.dp` directional scroll hysteresis (resets on direction flip); restore `spring(dampingRatio = 0.9f, stiffness = 500f)` (~`340ms`), hide `280ms` `Decelerate(1.6f)` | Slides top bar to `-(headerHeight + 12.dp)` and bottom dock to `+(barHeight + bottomInset + 8.dp)` while syncing `SurfaceControl` blur slots frame-by-frame to zero orphan blur |
| **Full-Screen Settings Page Slide (`Method 1`)** | `340ms`, `PathInterpolator(0.20f, 0f, 0f, 1f)`, parallax `-22%`, dimming scrim `0% ↔ 10%`, `20.dp` left-edge drop shadow | Snapshots full outgoing `CoordinatorLayout` (`AppBarLayout` + large/inline title + search pill + cards) BEFORE fragment swap, settles incoming layout behind snapshot (`1–2` vsyncs), then slides entire screen `+100% → 0%` on push and `0% → +100%` on back button / system back pop (zero header snap, zero partial-pane tearing, hardware layer composited at 120Hz) |
| **Zero-Frame Transition & Tint Hygiene** | Synchronous `OnHierarchyChangeListener` + tint-immune `Drawable` + unthrottled O(1) `OnPreDrawListener` guard | Never rely on throttled (`80–120ms`) `OnPreDrawListener` loops to override Material You tints on newly inflated overlays (e.g., Tab Switcher `+` buttons) — intercept BEFORE `performDraw()` on frame 0 and cross-mask underlying foreground views during fade transitions to prevent 1-frame double-bar overlap |
| **COUI Floating Popup / Context Menu Open (`COUI-Kit` `CouiMenuMotion`)** | 3-channel springs (`stiffness = (2π/response)²`, `dampingRatio = 1 - bounce`): **Scale** `response = 0.40f, bounce = 0.20f` (`damping = 0.80f, stiffness ≈ 247`), **Opacity** `response = 0.27f, bounce = 0f`, **Path** `response = 0.29f, bounce = 0.13f` (`130px` cubic Bézier gravity arc from anchor) | Scale + alpha + subtle anchor translation pop in together smoothly with organic COUI bounce; Android View equivalent: `scale 0.86f -> 1.0f` (`240ms` `OvershootInterpolator(0.85f)` or `SpringAnimation` `0.80f / 250f`) + `alpha 0f -> 1f` (`160ms` `DecelerateInterpolator(1.6f)`) + `translationY 10dp -> 0dp` |
| **COUI Floating Popup / Context Menu Dismiss (`COUI-Kit` `CouiMenuMotion`)** | 3-channel zero-bounce springs: **Scale** `response = 0.21f, bounce = 0f`, **Opacity** `response = 0.23f, bounce = 0f`, **Path** `response = 0.26f, bounce = 0f` | Snappy zero-overshoot shrink & fade (`scale 1.0f -> 0.90f`, `alpha 1f -> 0f` over `150ms` `PathInterpolator(0.3f, 0f, 0.8f, 1f)`) |
| **COUI Scale Visibility (`CouiScaleVisibility`)** | Foreground scale + alpha + optional foreground blur transition (`rememberCouiScaleVisibility`) | Keeps overlay mounted (`isPresent = true`) until scale, alpha, and blur settle cleanly; never wrap popups/dialogs in `if (visible)` which destroys the window before exit animation plays |

Never cancel a running spring mid-gesture with a hard jump—redirect `animateTo(target)` / `animateToFinalPosition(target)` so existing velocity carries smoothly across rapid taps or reversals.

---

## 3. Dual English & Indonesian (EN / ID) Localization Rules

When shipping ColorOS companion UIs or system settings strings for bilingual (English + Indonesian) users:

1. **Default `values/strings.xml` = Concise Natural English**; provide complete parity in `values-in/strings.xml` (`b+id` / legacy Android `in` qualifier—Android resolves Indonesian system locale to `values-in` across all API levels!).
2. **Short Labels Inside Pill Buttons & Stacked Dialogs:** Indonesian strings are often 15–30% longer than English (e.g., `"Turn off"` -> `"Matikan"`, `"Custom charging limit"` -> `"Batas pengisian kustom"`). Ensure pill buttons (`ContinuousCapsule`, `minHeight = 46.dp`) allow 1-line `TextOverflow.Ellipsis` or automatic vertical button stacking in dialogs (`CouiDialogButton`).
3. **Clear Status Badges & Honest Wording:** Keep preference titles under ~3–4 words (`"Smart charging protection"`, `"Disable memory killer"`) and place technical caveats cleanly into summary/footer strings.
