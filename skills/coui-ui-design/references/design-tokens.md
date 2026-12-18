# ColorOS 17 (COUI) Design Tokens & Physical Constants

Calibrated against native ColorOS 17 Settings subpages (`Mobile network`, `Personal hotspot`, `Battery health`), `com.oplus.uxdesign` / `Theme.COUI`, `ItosEO/COUI-Kit`, `suqi8/coui`, `MiToverG422/ONextBox`, `ampereforest/dada_esim_compat`, and `Kyant0/Capsule`.

---

## 1. Surface & Semantic Color Roles (Light vs. Dark AMOLED)

ColorOS 17 uses an **inverted background hierarchy**: soft cool off-white page canvas + crisp pure white cards in Light Mode, and true `#000000` AMOLED canvas + `#1C1C1E` (or translucent white) cards in Dark Mode. Dialogs and bottom sheets always sit on elevated opaque surfaces (`#FFFFFF` / `#1C1C1E`), never gray canvas.

| Token Role | Light Mode | Dark Mode (AMOLED) | COUI / Android Usage |
|---|---|---|---|
| `background` (Page Canvas) | **`#F0F1F3`** (ColorOS 17 V6 Settings & system canvas) | `#000000` | Root scrollable `Scaffold` / page background (`#EBECEE` subtle top scroll-under scrim) |
| `card` (`couiColorCardBackground`) | `#FFFFFF` | `#1C1C1E` (or `#1AFFFFFF` 10% white over `#000000`) | Grouped & standalone `20.dp` squircle preference cards |
| `topBarLiquidGlassButton` | `Color(0xB8F6F7F9)` (`#F6F7F9` translucent over `LayerBackdrop`, `0.75.dp` specular rim `alpha = 0.90f`, diffuse shadow `radius = 18.dp, offset = (0.dp, 5.dp), alpha = 0.09f`) | `Color(0x28FFFFFF)` (translucent over `LayerBackdrop`, `0.75.dp` specular rim `alpha = 0.45f`, diffuse shadow `radius = 18.dp, offset = (0.dp, 5.dp), alpha = 0.32f`) | `46.dp` circular `Kyant0/AndroidLiquidGlass` (`com.kyant.backdrop`) back button with live `vibrancy()`, `blur(4.dp)`, `lens(10.dp, 20.dp, depthEffect = true)` |
| `floatingNavBarMaterial` (`TYPE_FRAMEWORK_BOTTOM_BAR`) | `25px` backdrop blur + `Color(0xB3666666)` (`ColorDodge`) + `Color(0x99F5F5F5)` (`Luminosity`); opaque fallback `?couiColorBar` = `#FAFAFA` | `25px` backdrop blur + `Color(0x80666666)` (`Overlay`) + `Color(0xB3262626)` (`Luminosity`); opaque fallback `?couiColorBar` = `#1E1E1E` | `56.dp` `FloatingNavigationBar` (`TYPE_FRAMEWORK_CAPSULE_3` stroke) & `44.dp` `FloatingToolbar` (`TYPE_FRAMEWORK_CAPSULE_5` stroke) with `24.dp` (`alpha = 45/255`, `yOffset = 0.2 * radius`) caustic shadow |
| `floatingNavBarItemContent` | Selected `#E6000000` (`labelPrimary`) or `#0080FF`; Unselected `#B8000000` (`labelPrimaryVariant`, `alpha = 0xB8/255f`); Disabled `#42000000` | Selected `#E6FFFFFF` (`labelPrimary`) or `#1A8CFF`; Unselected `#B8FFFFFF` (`labelPrimaryVariant`, `alpha = 0xB8/255f`); Disabled `#4DFFFFFF` | `70.dp × 48.dp` `FloatingNavigationBarItem` (`24.dp` icon + `10.dp` fixed-dp label) |
| `settingsSearchCapsule` | `#FFFFFF` fill + `0.5.dp` `#12000000` hairline contour; `#8C8C8C` Fluent `search-24-regular` (`19.dp`) + `"Search"` (`15.sp`) | `#1C1C1E` fill + `0.5.dp` `#1EFFFFFF` hairline contour; `#8AFFFFFF` Fluent `search-24-regular` (`19.dp`) + `"Search"` (`15.sp`) | `40–42.dp` full-capsule (`20–21.dp` radius), `16.dp` side margins, zero mic icon (`settings-coloros.jpg` / `suqi8/coui` `TopAppBarSearch`) |
| `oplusKawaseBlurPreset` | `OplusBlurParam[18]`: `[0]=3` (`QUALITY_KAWASE`), `[1]=2` (`MIRROR`), `[3]=4` (`GLOW_OVERLAY` `#99CDCDCD`/`#BFEEEEEE` SDR) or `5` (`GLOW_COLORDODGE`), `[16]=2` (`smoothCornerWeight`), Kawase dither `NoiseCoefficient=0.005f` | `OplusBlurParam[18]`: `[0]=3`, `[1]=2`, `[3]=2` (`OVERLAY` `#99262626` / `mixColor #99262626`), `[16]=2`, `PopupBlurRadiusPx=160` (`suqi8/coui` `MaterialBlur.kt`) | Native SurfaceFlinger & `OplusBlurManager` Kawase blur; in low-power mode cap blur at `min(r*0.5, 6.dp)` (`ONextBox`) |
| `liquidGlassDropletLens` | Clear SDF refractive droplet (`bevelWidth = 8.dp`, `refractionHeight = 4.dp`, `dispersion = 0.04f`, `enableBackdropBlur = false`), dual-lobe `30°/210°` `2px` specular rim | Clear SDF refractive droplet (`bevelWidth = 8.dp`, `refractionHeight = 4.dp`, `dispersion = 0.04f`, `enableBackdropBlur = false`), dual-lobe `30°/210°` `2px` specular rim | Interactive `LiquidGlassTabBar` magnifying droplet indicator (`380ms` `OvershootInterpolator(1.1f)`, `<=22%` volume-preserving liquid stretch, `1.06x` drag bulge) |
| `surface` (Dialog / Bottom Sheet) | `#FFFFFF` | `#1C1C1E` / `#1E1E1E` | Bottom sheet panels, modal dialogs (`coui_color_background_elevated`) |
| `container` / `menuSurface` | `#FFFFFF` (`CouiPresets.Light`) | `#242426`–`#333333` (`CouiPresets.Dark` `container = #333333`, elevated matte dark `#242426`–`#262629`) | Floating popups, dropdown & long-press context menus (`coui_color_surface_top`), `1px` hairline border `#14000000` Light / `#1FFFFFFF` Dark |
| `darkMatteControl` (Homescreen Search / Shortcut Circles) | `#FFFFFF` + `1px` `#14000000` contour | `#1E1E20` / `#242426` matte + `1px` `#1EFFFFFF` hairline (ZERO fake glossy bevel/thick white rim) | Matte ColorOS 17 search bars, shortcut circles, and non-glass floating pills over `#000000` AMOLED |
| `menuShadowLV4` (`CouiShadowDefaults.menu`) | `color = #30000000`, `elevation = 180.dp`, `lightY = -200.dp`, `lightZ = 10000.dp`, `lightRadius = 2000.dp` (API <34: `12.dp`, `alpha=0.12f`, `y=+3.dp`) | `color = #96000000`, `elevation = 36.dp`, `lightY = -1500.dp`, `lightZ = 10000.dp`, `lightRadius = 12000.dp` (API <34: `12.dp`, `alpha=0.24f`, `y=+3.dp`) | Soft diffused ambient shadow on `28.dp` floating COUI popup/context menus |
| `pressed` / `surfaceContainerHigh` | `#E8E9EB` | `#2C2C2E` / `#33FFFFFF` | List row press tint (`coui_color_card_pressed`) & `"You might be looking for"` footer |
| `accent` (COUI Blue — `CouiColor.Day/Night`) | `#0080FF` (Settings 17) / `#0066FF` (`coui_color_blue`) | `#1A8CFF` (Settings 17) / `#247CFF` (`_dark`) | Checked `Switch` track, primary CTA, borderless inline actions (`Copy`) |
| `accentOnSurface` | `#0080FF` / `#0066FF` | `#5C9DFF` | Theme-tinted links & icons inside dark cards |
| `switchTrackOff` (`secondary`) | `#D8DADC` | `#48484A` | Unchecked `44dp × 24dp` COUI switch track |
| `onSurface` (Primary Title) | `#E6000000` (90% black) | `#E6FFFFFF` (90% white) | Card row titles, top bar title, headlines |
| `onSurfaceSecondary` (Section Header) | `#7F7F7F` | `#8AFFFFFF` (54% white) | Section group titles (`eSIM Profiles`, `Tethering`, `Advanced`) |
| `onSurfaceVariantSummary` (Subtitle / Value) | `#8C8C8C` | `#73FFFFFF` (45% white) | Row summaries, trailing status values (`Off`, `80%`, `5240 mAh`) |
| `disabled` / `chevron` | `#4D000000` | `#4DFFFFFF` | Disabled titles & trailing `>` chevrons |
| `outlineVariant` / `dividerLine` | `#14000000` (8% black) | `#24FFFFFF` (14% white) | `1.dp` card-internal dividers inset `16.dp` horizontally |
| `windowDimming` | `#33000000` (20% black) | `#99000000` (60% black) | Modal dialog & bottom-sheet scrim (`coui_color_mask`) |
| `sliderBackground` | `#0D000000` | `#1AFFFFFF` | Unfilled seekbar/slider capsule track |
| `sliderKeyPoint` | `#F2F2F2` | `#595959` | Section seekbar tick marks (`coui_section_seekbar`) |

### Semantic Status Palette (`CouiColor`)

| Role | Light (`CouiColor.Day`) | Dark (`CouiColor.Night`) | Low-Profile Pill Container |
|---|---|---|---|
| Blue (Primary / Route) | `#0080FF` | `#5C9DFF` | `#180080FF` / `#331A8CFF` |
| Green (Healthy / Active) | `#1F9D55` (`#00BD13` system) | `#4ADE80` (`#24B232` system) | `#1A1F9D55` / `#294ADE80` |
| Yellow (Caution / Pending) | `#FFB200` | `#E5A100` | `#1FFFB200` / `#2EE5A100` |
| Orange (Alert) | `#FF7700` | `#F08222` | `#1FFF7700` / `#2EF08222` |
| Red (Error / Destructive) | `#EB3B2F` (`#DB382C` label) | `#EB493D` (`#FF6C61` label) | `#22EB3B2F` / `#38EB493D` |

### Material You Dynamic Seeding Compatibility (`CouiMaterial3Style`)

When integrating COUI components inside a Material 3 / Monet dynamic-color host app (instead of `Theme.COUI`), initialize `COUI-Kit` with `CouiMaterial3Style()`:

```kotlin
class App : Application() {
    override fun onCreate() {
        super.onCreate()
        Coui.initialize(defaultStyle = CouiMaterial3Style())
    }
}
```

`CouiMaterial3Style` dynamically binds `MaterialTheme.colorScheme.primary`, `surface`, `surfaceBright`, `onSurface`, `outlineVariant`, and `background` into `CouiColorScheme` while preserving COUI continuous squircle geometry, spring physics, and `44.dp × 24.dp` switch proportions.

---

## 2. Continuous Squircle Radii & Spacing Scale

Never mix circular `RoundedCornerShape` on primary surfaces—always use `ContinuousRoundedRectangle` (`Kyant0/Capsule`) or `CouiShape` (`COUI-Kit`, $L_p$ zero-isoline with `CouiCornerWeight = 2.5f` general / `3.0f` page cards):

| Surface / Element | Recommended Radius | Notes |
|---|---|---|
| Preference Card / Standalone Card | `20.dp` (`Capsule`) – `24.dp` (`CouiShape(24.dp, 3f)`) | Legacy COUI `1.28x` extension makes `20.dp` `ContinuousRoundedRectangle` match `24.dp` `CouiShape` |
| Dual-column Hero Card (e.g., SIM 1 / SIM 2) | `20.dp` continuous | `12.dp` horizontal gap between paired cards |
| Dialogs & Floating Modals | `24.dp`–`28.dp` continuous | Floating bottom dialogs inset `16.dp` horizontally |
| Bottom Sheet Top Corners | `28.dp` continuous | `coui_panel_os_16_1_radius_28_dp` |
| Popup Menus / Context Menus (`COUI-Kit`) | `28.dp` continuous (`CouiMenuDefaults.shape = CouiShape(28.dp)`) | `widthIn(160.dp..256.dp)` (up to `300.dp` for media/image context menus), `8.dp` vertical padding, `40–46.dp` item height, `20.dp` leading icon + `12.dp` gap, `1.dp` group divider (`5.dp` gap); legacy OS 16.1 dropdown fallback `16.dp` |
| Buttons, Chips, Floating Docks | `ContinuousCapsule` (`50%`) | `coui_btn_large_height_min = 44.dp–46.dp` |
| TopBar Liquid Glass Back Button | `CircleShape` (`46.dp`) | `Kyant0/AndroidLiquidGlass` (`drawBackdrop`): `Color(0xB8F6F7F9)` light / `Color(0x28FFFFFF)` dark fill, `0.75.dp` `HighlightStyle.Default` specular rim, `18.dp` radius (`5.dp` Y offset) diffuse ambient shadow, `24.dp`–`25.dp` wide-winged `1.65.dp`-stroke arrow |

> **Anti-Pattern Callout (No Inline Colored Status Pills on Settings Rows):**
> Authentic ColorOS 17 Settings subpages (`Personal hotspot`, `Mobile network`, `Battery health`) **NEVER** place inline colored pill badges (`"eSIM"`, `"Active"`, `"SIM 2"`, `"Checking"`) beside preference row titles. Always express active/routing state through a clean `16.sp` Medium row title, a single- or two-line `13.sp` `#8C8C8C` summary subtitle, and the `44.dp × 24.dp` `CouiSwitch` (`ON` / `OFF`) or trailing `#8C8C8C` status text.

### Layout Metrics (Calibrated to ColorOS 17 Settings Subpages)

- **Page outer screen margin:** `16.dp`
- **Card spacing (unlabelled):** `12.dp` between stacked standalone cards
- **Section header spacing:** `8.dp` top spacer + `padding(start = 16.dp, end = 16.dp, top = 10.dp, bottom = 6.dp)` inside `16.dp` list padding = **`32.dp` total inset from screen edge**
- **Settings row density:** `minHeight = 52.dp`, internal `PaddingValues(horizontal = 16.dp, vertical = 14.dp)` (no bulky left icon boxes and no inline colored status pills on standard text/toggle rows)
- **Internal dividers:** `1.dp` `#14000000` (light) / `#24FFFFFF` (dark), inset `16.dp` horizontally to align cleanly with row text
- **Detail TopBar height:** `64.dp` below `WindowInsets.statusBars`, overlaid as a sibling above the `Modifier.layerBackdrop(backdrop)` scrollable container with a translucent vertical gradient scrim so cards glide and refract underneath the `46.dp` Liquid Glass back button

- **Settings category & search progressive-blur tokens (ColorOS 17 `Settings.apk`):**
  - `coui_color_background_with_card`: `#FFF0F1F2` Light / `#FF000000` Dark
  - `homepage_appbar_blur_extra_height`: `14.0.dp` (apron below collapsed AppBar / search bar; default `AppBarBlurOverlayView` scroll-driven extra height `24.0.dp`; fade threshold `30.0.dp`)
  - `AppBarBlurParams`: `startBlurRadius = 30.0f` (`sigma = radius / 3`), `endBlurRadius = 0.0f`, `gradientBlurSpeed = 3.0f` (`ratio = 1 - pow(1 - linear, 3.0)`), Light `GradientBackgroundDrawable` stops `pos=[0.0, 0.4, 1.0]` / `alpha=[0.0, 0.7, 1.0]`, Dark stops `pos=[0.0, 1.0]` / `alpha=[0.0, 0.4]` (for rich web `SurfaceView` overlays, cap translucent gradient top at `0x4DFFFFFF` `~30%` Light / `0x70000000` `~44%` Dark so scrolled content stays clearly visible underneath)
  - `COUISearchBar` (`mMaterialType = 0`, `TYPE_FRAMEWORK_TOP_BAR_BLUR`): row `52.0.dp`, capsule `40.0.dp`, corner `18.0.dp`–`20.0.dp`, horizontal padding `16.0.dp`, text `15.0.sp` (`includeFontPadding = false`), `search_view_window_mask = #00000000` Light / `#B3000000` Dark, `coui_search_bar_no_blur_solid = #64FFFFFF`, `coui_searchview_hint_bg_color_normal_{light,dark} = #0D000000 / #26FFFFFF`

---

## 3. Typography Scale

Always prefer ColorOS system OplusSans (`sys-sans-en` -> `SysSans-En-Regular.ttf` / `sans-serif` -> `SysFont-Regular.ttf` on ColorOS 17) and clean single-line alignment on COUI rows:

```kotlin
TextStyle(
    fontFamily = FontFamily.SansSerif,
    platformStyle = PlatformTextStyle(includeFontPadding = true),
    lineHeightStyle = LineHeightStyle(
        alignment = LineHeightStyle.Alignment.Top,
        trim = LineHeightStyle.Trim.LastLineBottom,
        mode = LineHeightStyle.Mode.Minimum,
    )
)
```

| Role | Size | Weight | Color / Usage |
|---|---|---|---|
| Expanded Large Title | `32.sp`–`40.sp` | `Bold` (`700`) | `onSurface`, inside collapsible `LargeTopAppBar` |
| Detail TopBar Title | `19.5.sp`–`20.sp` | `Medium` (`500`) | Single-line ellipsis, `12.dp` right of `46.dp` Liquid Glass back button |
| Section Category Header | `13.sp` | `Medium` (`500`) | `#7F7F7F` light / `#8AFFFFFF` dark, `32.dp` total screen inset |
| Preference Row Title | `16.sp` | `Medium` (`500`) | `onSurface` (never append inline colored status pills beside row titles) |
| Preference Summary | `13.sp` | `Normal` (`400`) | `#8C8C8C` light / `#73FFFFFF` dark, `2.dp` below title |
| Trailing Value / Action | `14.sp` | `Normal` (value) / `Medium` (action) | `#8C8C8C` for passive status (`Off`, `80%`), `#0080FF` for borderless inline actions (`Copy`) |
| Menu Item Typography (`CouiTypography.menuItem`) | `14.sp`–`15.sp` | `Medium` (`500`) | `lineHeight = 20.sp`, `letterSpacing = 0.1.sp`, `#E6000000` Light / `#E6FFFFFF` Dark (`0.38f` disabled), paired with `20.dp` leading icon + `12.dp` spacing |
| Pill Button Label | `16.sp` | `Medium` (`500`) | Centered in `ContinuousCapsule` (`minHeight = 46.dp`) |

---

## 4. Authentic ColorOS ROM Haptic Feedback Constants

Do **not** use generic heavy `LONG_PRESS` vibrations when Oplus ROM haptic codes are available. Always gate with `view.isAttachedToWindow`:

| Event | Constant Code | Enum / Usage | Fallback on Non-Oplus ROMs |
|---|---|---|---|
| Switch Toggle / Inline Action Tap | **`302`** | `CouiHapticFeedback.Switch` | `HapticFeedbackConstants.CLOCK_TICK` |
| List Overscroll / Edge | **`307`** | `CouiHapticFeedback.ScrollEdge` | Omit or subtle edge feedback |
| Picker / Slider Detent | **`308`** | Section seekbar step / wheel tick | `302` -> `SEGMENT_TICK` (`26`) -> `CLOCK_TICK` |
