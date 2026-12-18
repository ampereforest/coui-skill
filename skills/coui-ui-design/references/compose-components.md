# ColorOS 17 Jetpack Compose Component Blueprints

Production-tested patterns synthesized from native ColorOS 17 Settings (`Mobile network`, `Personal hotspot`, `Battery health`), **`ItosEO/COUI-Kit`**, **`MiToverG422/ONextBox`**, **`ampereforest/dada_esim_compat`**, **`suqi8/coui`**, **`Kyant0/Capsule`**, and **`Kyant0/AndroidLiquidGlass`**.

---

## 1. Gradle Dependencies

```kotlin
dependencies {
    // Option A: ItosEO/COUI-Kit (ColorOS 17 switches, haptics, springs, squircles, effects)
    implementation("io.github.itoseo:coui:0.0.1-alpha11")
    implementation("io.github.itoseo:coui-icons:0.0.1-alpha11")       // Optional system icons
    implementation("io.github.itoseo:coui-material3:0.0.1-alpha11")   // Optional Material 3 Monet bridge

    // Option B: Kyant0 continuous G2 squircle geometry & Liquid Glass backdrop refraction
    implementation("io.github.kyant0:capsule:2.1.0")
    implementation("io.github.kyant0:backdrop:2.0.1")
}
```

> **Kotlin `2.3.x` vs `2.4.x` Vendoring Note for `com.kyant.backdrop`:**
> Upstream `io.github.kyant0:backdrop:2.0.1` is published with Kotlin `2.4.10` / Compose `1.12.0` metadata. For Android projects on Kotlin `2.2.x`–`2.3.x` / Compose `1.10.x`, vendor the 30 pure-Kotlin files from `Kyant0/AndroidLiquidGlass` (`backdrop/src/{commonMain,androidMain}/kotlin/com/kyant/backdrop/`) directly into `app/src/main/java/com/kyant/backdrop/` alongside `com.kyant.capsule`, merging the 4 `androidMain` `actual` files (`Platform.kt`, `RuntimeShader.kt`, `internal/Paint.kt`, `internal/RenderEffect.kt`) and removing the optional `com.kyant.shapes.RoundedRectangularShape` branch in `effects/Lens.kt` and `@Language("AGSL")` annotation in `internal/Shaders.kt`.

---

## 2. Continuous Squircle Cards, Text-First Rows (No Inline Status Pills) & Inset Dividers

Never tint secondary clickable cards gray, omit bulky left icon boxes on standard Settings subpage rows so all row titles align cleanly at `16.dp` internal padding (`32.dp` from screen edge), and **NEVER place inline colored status pills** (`"eSIM"`, `"Active"`, `"SIM 2"`, etc.) next to preference row titles. Use **`1.dp` `#14000000`** (light) / **`#24FFFFFF`** (dark) dividers inset **`16.dp`** horizontally **only between** adjacent rows inside multi-row cards.

```kotlin
@Composable
fun CouiCard(
    modifier: Modifier = Modifier,
    cornerRadius: Dp = 20.dp,
    backgroundColor: Color = CouiTheme.colors.surfaceContainer, // #FFFFFF light / #1C1C1E dark
    content: @Composable ColumnScope.() -> Unit,
) {
    val shape = remember(cornerRadius) { ContinuousRoundedRectangle(cornerRadius) }
    Column(
        modifier = modifier
            .fillMaxWidth()
            .clip(shape)
            .background(backgroundColor, shape),
        content = content,
    )
}

@Composable
fun CouiSmallTitle(text: String, modifier: Modifier = Modifier) {
    Text(
        text = text,
        fontSize = 13.sp,
        fontWeight = FontWeight.Medium,
        color = CouiTheme.colors.onSurfaceSecondary, // #7F7F7F light / #8AFFFFFF dark
        modifier = modifier.padding(start = 16.dp, end = 16.dp, top = 10.dp, bottom = 6.dp),
    )
}

@Composable
fun CouiDivider(
    horizontalInset: Dp = 16.dp,
    thickness: Dp = 1.dp,
    color: Color = CouiTheme.colors.dividerLine, // #14000000 light / #24FFFFFF dark
) {
    Canvas(
        modifier = Modifier
            .fillMaxWidth()
            .padding(horizontal = horizontalInset)
            .height(thickness),
    ) {
        val px = thickness.toPx().coerceAtLeast(1f)
        drawLine(color = color, strokeWidth = px, start = Offset(0f, px / 2f), end = Offset(size.width, px / 2f))
    }
}
```

For inline actions (such as copying an EID or displaying status), prefer **borderless right-aligned text** (`14.sp` Medium `#0080FF` for actions, `14.sp` Normal `#8C8C8C` for passive values) + haptic `302` on tap, rather than outlined pill buttons.

---

## 3. ColorOS 17 Whole-Row Switch Pattern (`44.dp × 24.dp`)

Key ColorOS 17 Switch constants:
- Track: `44.dp × 24.dp`, `CircleShape` / `ContinuousCapsule`, `#0080FF` checked / `#D8DADC` unchecked (light)
- Thumb: `18.dp` white circle (`3.dp` inner inset)
- Motion: `toggleResponse = 0.4f`, `toggleBounce = 0.3f`, horizontal stretch `1.3x` at `p ≈ 0.347`
- Haptics: ROM constant **`302`** (`CouiHapticFeedback.Switch`) with `CLOCK_TICK` fallback

Always attach `Modifier.toggleable(...)` to the **entire row** with `indication = null`, sharing `MutableInteractionSource` with the `Switch` (`onCheckedChange = null`):

```kotlin
fun performCouiSwitchHaptic(view: android.view.View) {
    if (view.isAttachedToWindow && !view.performHapticFeedback(302)) {
        view.performHapticFeedback(HapticFeedbackConstants.CLOCK_TICK)
    }
}

@Composable
fun CouiSwitchPreferenceRow(
    title: String,
    checked: Boolean,
    onCheckedChange: (Boolean) -> Unit,
    summary: String? = null,
    enabled: Boolean = true,
) {
    val view = LocalView.current
    val interactionSource = remember { MutableInteractionSource() }

    Row(
        modifier = Modifier
            .fillMaxWidth()
            .heightIn(min = 52.dp)
            .toggleable(
                value = checked,
                enabled = enabled,
                role = Role.Switch,
                interactionSource = interactionSource,
                indication = null,
                onValueChange = { next ->
                    performCouiSwitchHaptic(view)
                    onCheckedChange(next)
                },
            )
            .padding(horizontal = 16.dp, vertical = 14.dp),
        verticalAlignment = Alignment.CenterVertically,
    ) {
        Column(modifier = Modifier.weight(1f).padding(end = 12.dp)) {
            Text(
                text = title,
                fontSize = 16.sp,
                fontWeight = FontWeight.Medium,
                color = CouiTheme.colors.onSurface,
            )
            if (!summary.isNullOrEmpty()) {
                Text(
                    text = summary,
                    fontSize = 13.sp,
                    color = CouiTheme.colors.onSurfaceVariantSummary,
                    modifier = Modifier.padding(top = 2.dp),
                )
            }
        }
        CouiSwitch(
            checked = checked,
            onCheckedChange = null, // Row owns click & semantics
            enabled = enabled,
        )
    }
}
```

---

## 4. Floating Detail TopBar & `46.dp` `Kyant0/AndroidLiquidGlass` Circular Back Button (`LayerBackdrop` Scroll-Under Refraction)

Detail subpages (`Mobile network`, `Personal hotspot`, `Battery health`, `Manage eSIM`) float a **`64.dp`** top bar below `WindowInsets.statusBars` as a **sibling overlaid above** a full-screen `Modifier.layerBackdrop(backdrop)` scrollable container so cards slide *under* the header and visibly refract inside the `46.dp` circular glass back button—with **no redundant right-bar icons**:

> **Critical Layer Architecture Rule:**
> Attach `Modifier.layerBackdrop(backdrop)` to the scrollable background container (`Box` wrapping `LazyColumn`), and place `CouiTopAppBar(backdrop = backdrop, ...)` as a **sibling** above it inside the root `Box`. Never place a `drawBackdrop` composable inside its own `layerBackdrop` subtree.

1. **`46.dp` `CircleShape` `Kyant0/AndroidLiquidGlass` (`com.kyant.backdrop`) back button:**
   - **Real-time effects (`API >= 33`):** `vibrancy()`, `blur(4f.dp.toPx())`, `lens(refractionHeight = 10f.dp.toPx(), refractionAmount = 20f.dp.toPx(), depthEffect = true)`
   - **Specular rim (`Highlight`):** `Highlight(width = 0.75.dp, alpha = if (isDark) 0.45f else 0.90f, style = HighlightStyle.Default)` — crisp bright `#FDFDFD`–`#FEFEFE` rim with zero harsh dark `1px` border ring
   - **Diffuse ambient drop shadow (`Shadow`):** `Shadow(radius = 18.dp, offset = DpOffset(0.dp, 5.dp), color = Color.Black.copy(alpha = if (isDark) 0.32f else 0.09f))` matching the wide soft downward shadow (`+19px` peak fading to `+49px`) measured on `hotspot-ui.jpg`
   - **Translucent surface fill (`onDrawSurface`):** `drawRect(if (isDark) Color(0x28FFFFFF) else Color(0xB8F6F7F9))` (`#F6F7F9` frosted glass in Light Mode, `#28FFFFFF` in Dark Mode)
   - **Icon geometry:** Sleek wide-winged **`24.dp`–`25.dp`** back arrow canvas (`~20.3dp × 16.6dp` glyph bounds) with refined **`1.65.dp`** rounded stroke (`startX = 0.14f`, `endX = 0.86f`, `headLen = 0.30f`, `headHeight = headLen * 0.92f`)
   - **Press motion:** `spring(dampingRatio = 0.70f, stiffness = 600f)` scaling to `0.94f`
2. **Translucent Top Scrim & Title:**
   - Top bar uses a soft translucent vertical gradient scrim (`colors.surface.copy(alpha = 0.90f)` → `colors.surface.copy(alpha = 0.65f)` → `Color.Transparent`) so scrolled cards remain visible as they pass behind the `46.dp` Liquid Glass button.
   - Title: `19.5.sp`–`20.sp` `FontWeight.Medium`, `12.dp` right of the `46.dp` circular button, single-line ellipsis.

```kotlin
@Composable
fun CouiBackButton(
    onClick: () -> Unit,
    backdrop: Backdrop? = null,
    modifier: Modifier = Modifier,
) {
    val colors = CouiTheme.colors
    val interactionSource = remember { MutableInteractionSource() }
    val isPressed by interactionSource.collectIsPressedAsState()
    val scale = remember { Animatable(1f) }
    LaunchedEffect(isPressed) {
        scale.animateTo(
            targetValue = if (isPressed) 0.94f else 1f,
            animationSpec = spring(dampingRatio = 0.70f, stiffness = 600f),
        )
    }

    val isDark = colors.isDark
    val surfaceColor = if (isDark) Color(0x28FFFFFF) else Color(0xB8F6F7F9)

    val glassModifier = if (backdrop != null && Build.VERSION.SDK_INT >= Build.VERSION_CODES.TIRAMISU) {
        Modifier.drawBackdrop(
            backdrop = backdrop,
            shape = { CircleShape },
            effects = {
                vibrancy()
                blur(4f.dp.toPx())
                lens(
                    refractionHeight = 10f.dp.toPx(),
                    refractionAmount = 20f.dp.toPx(),
                    depthEffect = true,
                )
            },
            highlight = {
                Highlight(
                    width = 0.75.dp,
                    alpha = if (isDark) 0.45f else 0.90f,
                    style = HighlightStyle.Default,
                )
            },
            shadow = {
                Shadow(
                    radius = 18.dp,
                    offset = DpOffset(0.dp, 5.dp),
                    color = Color.Black.copy(alpha = if (isDark) 0.32f else 0.09f),
                )
            },
            onDrawSurface = {
                drawRect(surfaceColor)
            },
        )
    } else {
        // API < 33 graceful fallback
        Modifier
            .shadow(
                elevation = if (isDark) 0.dp else 10.dp,
                shape = CircleShape,
                ambientColor = Color(0x24000000),
                spotColor = Color(0x1E000000),
            )
            .clip(CircleShape)
            .background(if (isDark) Color(0x28FFFFFF) else Color(0xCCF6F7F9))
    }

    Box(
        modifier = modifier
            .size(46.dp)
            .graphicsLayer {
                scaleX = scale.value
                scaleY = scale.value
            }
            .then(glassModifier)
            .clickable(
                interactionSource = interactionSource,
                indication = null,
                onClick = onClick,
            ),
        contentAlignment = Alignment.Center,
    ) {
        val arrowColor = colors.onSurface
        Canvas(modifier = Modifier.size(24.dp)) {
            val stroke = 1.65.dp.toPx()
            val cy = size.height * 0.50f
            val startX = size.width * 0.14f
            val endX = size.width * 0.86f
            val headLen = size.width * 0.30f
            val headHalfH = headLen * 0.92f

            drawLine(
                color = arrowColor,
                start = Offset(startX + stroke * 0.35f, cy),
                end = Offset(endX, cy),
                strokeWidth = stroke,
                cap = StrokeCap.Round,
            )
            val chevron = Path().apply {
                moveTo(startX + headLen, cy - headHalfH)
                lineTo(startX, cy)
                lineTo(startX + headLen, cy + headHalfH)
            }
            drawPath(
                path = chevron,
                color = arrowColor,
                style = Stroke(width = stroke, cap = StrokeCap.Round, join = StrokeJoin.Round),
            )
        }
    }
}
```

### Root Screen Layout with `rememberLayerBackdrop()` Scroll-Under Refraction

```kotlin
val backdrop = rememberLayerBackdrop()
val statusBarTop = WindowInsets.statusBars.asPaddingValues().calculateTopPadding()

Box(
    modifier = Modifier
        .fillMaxSize()
        .background(CouiTheme.colors.surface), // #F0F1F3 light / #000000 dark
) {
    // 1. Scrollable content layer captured by LayerBackdrop
    Box(
        modifier = Modifier
            .fillMaxSize()
            .layerBackdrop(backdrop)
            .background(CouiTheme.colors.surface),
    ) {
        CompositionLocalProvider(LocalOverscrollFactory provides CouiOverscrollFactory) {
            LazyColumn(
                state = listState,
                modifier = Modifier
                    .fillMaxSize()
                    .navigationBarsPadding(),
                contentPadding = PaddingValues(
                    start = 16.dp,
                    end = 16.dp,
                    top = statusBarTop + 68.dp,
                    bottom = 28.dp,
                ),
            ) {
                // CouiCard items...
            }
        }
    }

    // 2. Sibling floating ColorOS 17 Liquid Glass Top App Bar
    CouiTopAppBar(
        title = "Manage eSIM",
        onBack = onBack,
        backdrop = backdrop,
        modifier = Modifier.align(Alignment.TopCenter),
    )
}
```

---

## 5. ColorOS 17 Native `OverscrollEffect` (`SpringOverScroller` RK4 Physics)

Native ColorOS 17 lists smoothly translate vertically past top and bottom boundaries with progressive resistance (`0.4 * (1 - |offset| / screenSize)`) and RK4 spring rebound (`SPRING_BACK_FRICTION = 12.19f`, `SPRING_BACK_TENSION = 16f`, vertical tension multiple `2.15f`) — never stretching typography like AOSP `StretchOverscroll`.

> **Single-Screen vs Multi-Screen Rule (verified on live ColorOS 17 + `suqi8/coui`):**
> - **Multi-screen lists** (content taller than viewport): provide `CompositionLocalProvider(LocalOverscrollFactory provides CouiOverscrollFactory)`.
> - **Single-screen lists** (all cards fit inside viewport, `!canScrollForward && !canScrollBackward`): Compose's `Scrollable` skips `OverscrollEffect.applyToScroll`. Pair `LocalOverscrollFactory provides null` with `Modifier.couiOverScrollVertical()` (`DelegatingNode` + `nestedScrollModifierNode` + `LayoutModifierNode` `placeWithLayer` sharing the exact same `CouiReboundOverScroller` RK4 physics — zero `pointerInput` hacks!).
> Never attach `Modifier.nestedScroll().pointerInput().graphicsLayer { translationY = ... }` on the outside of a `LazyColumn`. Translating the same node that processes pointer input feeds offsets back into touch coordinates and races between `ACTION_UP` and `onPreFling`, causing inconsistent instant snap-backs.
> Always implement Jetpack Compose's native **`OverscrollEffect` + `OverscrollFactory`** (`LocalOverscrollFactory provides CouiOverscrollFactory`, as pioneered in `suqi8/coui`) with an internal `LayoutModifierNode` (`placeable.placeWithLayer(0, 0) { translationY = round(effect.offsetY); clip = true }`). Compose's `Scrollable` guarantees `applyToFling` runs on every release (even 0-velocity slow releases) and passes leftover fling velocity cleanly for over-fling overshoot (`37.31%` screen saturation) + edge haptic `307`.

```kotlin
object CouiOverscrollFactory : OverscrollFactory {
    override fun createOverscrollEffect(): OverscrollEffect = CouiOverscrollEffect()
    override fun equals(other: Any?): Boolean = this === other
    override fun hashCode(): Int = 17
}

// Usage (replaces AOSP StretchOverscroll cleanly across every LazyColumn / scrollable):
CompositionLocalProvider(LocalOverscrollFactory provides CouiOverscrollFactory) {
    LazyColumn(
        modifier = Modifier.fillMaxSize().navigationBarsPadding(),
        contentPadding = PaddingValues(start = 16.dp, end = 16.dp, top = statusBarTop + 68.dp, bottom = 28.dp),
    ) { /* CouiCard items */ }
}
```

Key physics constants (1:1 port of ColorOS 17 `COUIRecyclerView` / `SpringOverScroller` via `suqi8/coui`):
- **Drag resistance:** `delta * 0.4f * (1f - min(|offset| / screenHeight, 1f))`
- **Spring-back RK4:** Origami `friction = 12.19f`, `tension = 16f * 2.15f` (vertical) / `16f * 3.2f` (horizontal), stepped via `withFrameNanos`
- **Over-fling saturation:** `over * limit / sqrt(over² + limit²)` where `limit = screenHeight * 0.3731f`
- **Reverse fling threshold:** `6000 px/s` (flings back through edge and hands leftover velocity to `LazyColumn`)
- **Edge haptic:** `LocalView.current.performHapticFeedback(307)` on overscroll release (`dragTravel >= 10px`) or fling edge hit

> **Android View-Based `RecyclerView` / `ListView` / `ScrollView` Equivalent:** Never set `OVER_SCROLL_NEVER` (which blocks fling edge absorption!). Set `View.OVER_SCROLL_ALWAYS` and wire a custom `EdgeEffect` subclass (`draw() -> false`) into `mTopGlow`/`mBottomGlow` implementing `getDistance()`, `onPullDistance()`, `onAbsorb(velocity)` (`56–116.dp` peak stretch into RK4 rebound over `~500–580ms`), and `onRelease()`, translating child views (`child.setTranslationY(overscrollY)`) cleanly + ROM haptic `307`.

### 5.1 ColorOS 17 Thick `18.dp` Capsule Slider (`COUISeekBar`)

Never ship thin Material 3 bar-thumb sliders on ColorOS 17 Settings screens. Render an **`18.dp`-tall** continuous capsule (`r = 9.dp`, zero gap around thumb):
- **Inactive track:** `#E5E6EA` (Light) / `#2C2C2E` (Dark), full semicircular caps.
- **Active fill:** `#007AFF` (Light) / `#1A8CFF` (Dark), extending continuously from `trackL` to `thumbCenterX + r` (wrapping the thumb in a `2.2.dp` blue halo even at `0%`).
- **Circular white thumb:** `diameter = 13.6.dp` (`r = 6.8.dp`), `#FFFFFF` with soft ambient shadow (`0x26000000` Light / `0x38000000` Dark, `+0.7.dp` Y offset), positioned pixel-exact on touch travel (`trackSidePadding + fraction * trackWidth`).
- **Haptics:** Fire ROM haptic **`308`** (`COUI_HAPTIC_SLIDER`) on step value changes while pressed/dragging.

---

## 6. ColorOS 17 Liquid Glass Floating Navigation Bar (`COUIBottomFloatingNavigationBar`), Floating Toolbar & Refractive Droplet Tab Bar

Synthesized 1:1 from `suqi8/coui` (`FloatingNavigationBar.kt`, `FloatingToolbar.kt`, `.claude/skills/coui-app/references/scaffold.md`), `QWEA0/Liquid-Glass-Android` (`LiquidGlassTabBar.kt`, `GlassLensRenderer.kt`, `LIQUID_GLASS_V2.md`), and `Kyant0/AndroidLiquidGlass`:

### 6.1 Physical Metrics & Material Specification (`COUIBottomFloatingNavigationBar` / `FloatingNavigationBarDefaults`)

- **Capsule Container:** `Height = 56.dp`, `CornerRadius = 28.dp` (`CapsuleWeight = 1.0f` superellipse/capsule), `HorizontalPadding = 12.dp` inner padding, `ItemSpacing = 8.dp`, floating `HorizontalOutSidePadding = 16.dp` and `VerticalOutSidePadding = 16.dp` above `WindowInsets.navigationBars` / `captionBar`.
- **Navigation Items (`FloatingNavigationBarItem`):** 2 to 5 items, each `ItemMaxWidth = 70.dp` (shrinking equally if available width is smaller) × `ItemHeight = 48.dp` centered vertically in the `56.dp` capsule; `IconSize = 24.dp` (`IconTopPadding = 4.dp`), `LabelTopSpacing = 2.dp`, `LabelTextSize = 10.dp` (fixed `dp2px(10)` so font scale never clips labels); optional `LargeIconSize = 40.dp` rising `LargeIconOverflow = 14.dp` (`10.dp` above the capsule).
- **Item Colors:** Selected = `labelPrimary` (`#E6000000` light / `#E6FFFFFF` dark) or brand accent `#0080FF` / `#1A8CFF`; Unselected = `labelPrimary.copy(alpha = 0xB8 / 255f)` (`#B8000000` / `#B8FFFFFF`); Disabled = `#42000000` / `#4DFFFFFF`.
- **Slide-to-Select & Whole-Capsule Touch Motion:** Tapping an item or sliding a finger across the capsule updates `slideTarget` continuously as the finger moves and invokes `onClick` on the item where the finger lifts (`onMenuTouchMove`). Individual items have **no press ripple mask**; instead, the entire capsule responds with `couiTouchMotion` press scale & rubber-band drag-follow plus `SpotLightType.OpaqueMedium2` touch spotlight under the finger.
- **Expansion Slot & SDF Metaball Merge (`SearchBarMetaballShader`):** Optional `56.dp` (`ExpansionSlotSize`) accessory button (e.g., search or new tab) sits `12.dp` (`ExpansionSpacing`) beside the capsule. Showing/hiding animates via melt-ball spring (`response = 0.55f, bounce = 0.35f`), scaling `0.5f <-> 1.0f`, fading alpha linearly from `50%` capsule overlap, and rendering a real-time SDF metaball neck connecting the capsule and accessory while they overlap.
- **Show / Hide Springs:** `visible` animates alpha (`response = 0.2f`), scale `0.8f <-> 1.0f` (`response = 0.35f, bounce = 0.35f`), and `30px` (`HiddenBlurRadiusPx`) foreground blur (`response = 0.3f`).
- **COUI 17 Bottom-Bar Material (`TYPE_FRAMEWORK_BOTTOM_BAR` + `TYPE_FRAMEWORK_CAPSULE_3` + Caustic Shadow):**
  - **Backdrop Blur (`25px`):** Sampled from `LocalMaterialBackdrop` (recorded from the page content container via `Modifier.layerBackdrop(backdrop)` **outside** the bottom bar slot so the bar never self-samples):
    - **Light Mode:** `blurRadiusPx = 25f`, `layer1 = Color(0xB3666666)` (`BlendMode.ColorDodge`), `layer2 = Color(0x99F5F5F5)` (`BlendMode.Luminosity`), opaque fallback `#FAFAFA` (`?couiColorBar`).
    - **Dark Mode:** `blurRadiusPx = 25f`, `layer1 = Color(0x80666666)` (`BlendMode.Overlay`), `layer2 = Color(0xB3262626)` (`BlendMode.Luminosity`), opaque fallback `#1E1E1E` (`?couiColorBar`).
  - **Specular Rim & Inner Shadow (`ShadowEdgeShader`):**
    - `FloatingNavigationBar` (`TYPE_FRAMEWORK_CAPSULE_3`): Light `StrokeEffectParams(edgeAlpha = 0.25f, edgeWidth = 2.5f, edgeAngle = 0f, shadowFadeScale = 0.1f, shadowFadeIn = 1f, shadowFadeOut = 1f)`, Dark `StrokeEffectParams(0.8f, 2.5f, 0f, 0.03f, 1f, 1f)`.
    - `FloatingToolbar` (`44.dp` capsule in `76.dp` height, `TYPE_FRAMEWORK_CAPSULE_5`): Light `StrokeEffectParams(0.2f, 2.3f, 0f, 0.1f, 1f, 1f)`, Dark `StrokeEffectParams(0.8f, 2.5f, 0f, 0.03f, 1f, 1f)`, attach spring `response = 0.5f, bounce = 0.4f`, detach spring `response = 0.25f, bounce = 0f`.
  - **Caustic Drop Shadow:** `Shadow(radius = 24.dp, color = Color.Black, offset = DpOffset(0.dp, radius * 0.2f), alpha = 45f / 255f)`.

### 6.2 `suqi8/coui` Page Backdrop Wiring (`CouiPageScaffold` + `FloatingNavigationBar`)

```kotlin
// Always place bottomBar / floatingToolbar OUTSIDE the Modifier.layerBackdrop(backdrop) box
// and provide LocalMaterialBackdrop so the bar blurs the page behind it without self-sampling:
val backdrop = rememberPageBackdrop()
val materialBackdrop = rememberMaterialBackdropProvider(backdrop)

Scaffold(
    bottomBar = {
        CompositionLocalProvider(
            LocalPageBackdrop provides backdrop,
            LocalMaterialBackdrop provides materialBackdrop,
        ) {
            FloatingNavigationBar(
                expansion = {
                    FloatingNavigationBarAccessory(onClick = onSearch) {
                        Icon(COUIIcons.Search, contentDescription = null)
                    }
                },
            ) {
                tabs.forEachIndexed { index, tab ->
                    FloatingNavigationBarItem(
                        selected = selectedTab == index,
                        onClick = { selectedTab = index },
                        icon = tab.icon,
                        label = tab.label,
                    )
                }
            }
        }
    },
) { innerPadding ->
    Box(
        Modifier
            .fillMaxSize()
            .then(if (backdrop != null) Modifier.layerBackdrop(backdrop) else Modifier),
    ) {
        // Scrollable page content...
    }
}
```

### 6.3 Standalone Jetpack Compose / View Implementation (`Kyant0/AndroidLiquidGlass` + `QWEA0/Liquid-Glass-Android` Droplet Lens)

When building a ColorOS 17 Liquid Glass bottom navigation bar or browser toolbar without `suqi8/coui` KMP dependencies, combine `ColorOsToolbarGlass` (`25px` backdrop blur + ColorDodge/Overlay + Luminosity dual-tint layers + caustic drop shadow + `0.75.dp` specular rim) with an optional **interactive refractive glass droplet indicator** (`QWEA0/Liquid-Glass-Android` `LiquidGlassTabBar` / `GlassLensRenderer` 2.0):

- **Droplet Optical Profile:** Clear magnifying glass pill (`cornerRadius = 999f`, `enableBackdropBlur = false` so icons beneath the droplet remain sharp while refracting at the bevel edges, `bevelWidth = 8.dp`, `refractionHeight = 4.dp`, `dispersionStrength = 0.04f`, dual-lobe `pow(dot(N, -L), 4.5)` `2px` specular rim at `30° / 210°`).
- **Liquid Stretch & Drag Physics:** Switching tabs animates over `380ms` with `OvershootInterpolator(1.1f)` and volume-preserving liquid stretch (`stretch = 0.22f * min(1f, |dist| / (tabWidth * 3f))`, `scaleX = 1f + stretch * sin(pi * min(1.15f * t, 1f))`, `scaleY = 1f - 0.55f * stretch * s`), clamping `translationX` via `clampDropletX(x, scaleX)` so the stretched droplet never samples outside the bar bounds. Holding and dragging bulges the droplet (`scaleX = 1.06f, scaleY = 1.06f`) and snaps to the nearest tab on release.

```kotlin
object ColorOsToolbarGlass {
    const val BlurRadiusPx: Float = 25f
    fun firstTint(darkTheme: Boolean): Color = if (darkTheme) Color(0x80666666) else Color(0xB3666666)
    fun firstBlendMode(darkTheme: Boolean): BlendMode = if (darkTheme) BlendMode.Overlay else BlendMode.ColorDodge
    fun luminosityTint(darkTheme: Boolean): Color = if (darkTheme) Color(0xB3262626) else Color(0x99F5F5F5)
    fun fallbackBarColor(darkTheme: Boolean): Color = if (darkTheme) Color(0xFF1E1E1E) else Color(0xFFFAFAFA)
}

@Composable
fun CouiLiquidGlassBottomBar(
    backdrop: Backdrop,
    darkTheme: Boolean = CouiTheme.colors.isDark,
    modifier: Modifier = Modifier,
    content: @Composable RowScope.() -> Unit,
) {
    Row(
        modifier = modifier
            .windowInsetsPadding(WindowInsets.navigationBars)
            .padding(horizontal = 16.dp, vertical = 16.dp)
            .height(56.dp)
            .drawBackdrop(
                backdrop = backdrop,
                shape = { ContinuousCapsule },
                effects = {
                    vibrancy()
                    blur(ColorOsToolbarGlass.BlurRadiusPx)
                    lens(
                        refractionHeight = 12.dp.toPx(),
                        refractionAmount = 24.dp.toPx(),
                        depthEffect = true,
                    )
                },
                highlight = {
                    Highlight(
                        width = 0.85.dp,
                        alpha = if (darkTheme) 0.80f else 0.35f,
                        style = HighlightStyle.Default,
                    )
                },
                shadow = {
                    Shadow(
                        radius = 24.dp,
                        offset = DpOffset(0.dp, 4.8.dp),
                        color = Color.Black.copy(alpha = 45f / 255f),
                    )
                },
                onDrawSurface = {
                    drawRect(
                        color = ColorOsToolbarGlass.firstTint(darkTheme),
                        blendMode = ColorOsToolbarGlass.firstBlendMode(darkTheme),
                    )
                    drawRect(
                        color = ColorOsToolbarGlass.luminosityTint(darkTheme),
                        blendMode = BlendMode.Luminosity,
                    )
                },
            )
            .padding(horizontal = 12.dp),
        verticalAlignment = Alignment.CenterVertically,
        horizontalArrangement = Arrangement.spacedBy(8.dp),
        content = content,
    )
}
```

---

### 6.4 Real-Time 120fps `SurfaceView` Hardware Blur (`SurfaceControl` Effect Layers), Edge-to-Edge Frosted Top Header + `40.dp` Settings Search Capsule & Anchored Glass Flyout Menus

When building floating Liquid Glass UI over a `SurfaceView` (Chromium, video players, maps), HWUI `OplusViewBackgroundRenderEffect` / `RenderEffect` only captures the Activity window canvas and misses the punched-out `SurfaceView`, turning muddy gray. Instead, attach child `SurfaceControl` effect layers directly to every live `SurfaceView.getSurfaceControl()` (adapted from `InstaGlass/VideoBlur.kt`) paired with `Kyant0/AndroidLiquidGlass` (`HighlightStyle.Default` 45° directional SDF rim lighting + `ColorFilter.vibrancy()` `saturation = 1.5f`):

- **Calibrated Blur Radii:** `10.dp` (`~32px` @ 520dpi) on the bottom 3-piece floating nav bar; progressive `0 → 30px` (`sigma = radius / 3`) on the edge-to-edge top search header (avoid flat `>=22.dp` uniform blur, which smears underlying content into dull opaque gray); `13.dp` on the anchored `20.dp`-squircle flyout card.
- **ColorOS 17 Progressive-Blur Search AppBar (`AppBarBlurHelper`, `OplusRenderEffect` & `OplusGradientGaussianBlurEffect_OnePass`):**
  - Never paint a solid header background behind the search capsule (`AppBarLayout.setBackground(null)`, `elevation = 0.dp`, `hasDivider = false`), and never paint an opaque uniform tint box over the full header bounds. Web/list content must flow edge-to-edge from `y = 0` behind the status bar and capsule.
  - **Progressive Blur Zone & Scroll Ramp:** Extend `AppBarBlurOverlayView` down to **`appBar.bottom + 14.0.dp`** (`homepage_appbar_blur_extra_height = 14.0.dp`; default scroll-driven apron `24.0.dp`), fading overlay visibility linearly over the first `30.0.dp` of scroll (`alpha = min(1f, scrollPx / 30.dp)`) or staying active while floating over scrolling web content.
  - **Exact SkSL Ease-Out Cubic Blur Ramp (`OplusGradientGaussianBlurEffect_OnePass`):** ColorOS 17 drives progressive Gaussian blur via `startBlurRadius = 30.0f` (top), `endBlurRadius = 0.0f` (bottom apron edge), `isVertical = true`, `gradientBlurSpeed = 3.0f`:
    - Normalize bottom (`0.0`) to top (`1.0`): `linear = clamp(1.0 - coord.y / H, 0.0, 1.0)`.
    - Apply ease-out cubic curve: **`ratio = 1.0 - pow(1.0 - linear, 3.0)`**.
    - Dynamic kernel: `radius = int(maxRadiusPx * ratio)` (`<= 1` returns sharp unblurred pixels at the bottom apron; top reaches `sigma = radius / 3.0`), dithered with `interleavedGradientNoise` (`dot(coord, vec2(0.06711056, 0.00583715)) * 52.9829189`) to eliminate 8-bit banding.
  - **Browser `SurfaceView` Parity (`SurfaceControl` + Multi-Band Gradient Blur):** Because Android `SurfaceControl` cannot execute an HWUI `RenderEffect` shader directly over a punched `SurfaceView`, synthesize the same `0% -> ~50%` bottom-to-top progressive blur over a `SurfaceView` using stepped horizontal `SurfaceControl` `EffectLayer` bands (e.g., 5–6 overlapping sub-strips starting at `capsuleBottom + 14.dp` up to `y = 0`, stepping radius along `1 - (1 - t)^3` from `3.dp` -> `12–15.dp`, or `SurfaceControl.Transaction.setBlurRegions(sc, float[14][])`), keeping every band edge flush (`cornerRadius = 0px`) and lazily committing transactions only when visibility/crop changes for smooth 120fps scrolling.
  - **Translucent Gradient Overlay (`GradientBackgroundDrawable` vs Legible Scrolled Headers):**
    - Native `Settings.apk` uses monotone cubic Hermite stops from bottom (`0.0`) to top (`1.0`): Light `#FFF0F1F2` (`pos = [0.0, 0.4, 1.0]`, `alpha = [0.0, 0.7, 1.0]`); Dark `#FF000000` (`pos = [0.0, 1.0]`, `alpha = [0.0, 0.4]`).
    - When overlaying scrolling rich/multimedia web content (where faint text/images should stay visible cleanly up through the status bar without washing out into an opaque band), use a soft translucent top gradient starting at **`0%` opacity** `14.dp` below the capsule and ramping smoothly to **`~28%–35%` Light (`0x00FFFFFF -> 0x18FFFFFF -> 0x4DFFFFFF` / `#F4F5F7`)** and **`~40%–45%` Dark (`0x00000000 -> 0x24000000 -> 0x70000000`)** at `y = 0`.
  - **The status bar must participate seamlessly:** Let `SurfaceView` / content start at `y = 0`, set window `statusBarColor = Color.TRANSPARENT` and edge-to-edge fill transparent, apply status-bar inset as top padding on the toolbar container, and keep status-bar icon luminance locked to host theme (isolated from webpage `theme-color`).
  - **Capsule (`COUISearchBar` + `COUIMaterialBlurEffect`):** `52.0.dp` row enclosing a **`40.0.dp`** full-pill capsule (`18.0.dp`–`20.0.dp` corner radius), centered vertically with `4–6.dp` top clearance below status bar and `16.0.dp` side margins. ColorOS 17 framework material `TYPE_FRAMEWORK_TOP_BAR_BLUR` (`blur = 20f`): Light `#66333333` (`COLOR_DODGE`) + `#99F5F5F5` (`LUMINOSITY`) / translucent `#D8FFFFFF`–`#E6FFFFFF` over `SurfaceView`, Dark `#CC262626` (`OVERLAY`) + `#B37F7F7F` (`LUMINOSITY`) / `#962A2A2E`, paired with `TYPE_FRAMEWORK_CAPSULE_1` specular rim (`edgeAlpha = 0.2f`, `edgeWidth = 2.2f`) and zero harsh dark outline (`#0F000000` Light / `#22FFFFFF` Dark). `HomepageImpl` configures `setNoShadowInNormalState(true)`, `setNoMaterialInContent(false)`.
  - **Icon, Typography & Pixel-Exact Vertical Centering:** Use system OplusSans font (`Typeface.create("sys-sans-en", NORMAL)` / `"sans-serif"`, mapped to `SysSans-En-Regular.ttf` / `SysFont-Regular.ttf` on ColorOS 17), `15.0.sp` (`includeFontPadding = false`), `Gravity.START | Gravity.CENTER_VERTICAL`, inside `MATCH_PARENT`-height wrappers with `0px` vertical padding/margins so icon and URL/hint share exact mathematical centerline `capsuleHeight / 2`. Leading `20.dp` (`19.5.dp` optical glyph) ColorOS search lens (`12–13.dp` from left edge), `#686D74` Light / `#B3FFFFFF` Dark. Zero Cancel button at rest.
  - **Floating Glass Search Focus & Suggestions UI (Zero Solid Canvas Mask):**
    - When tapping an address/search pill over active content, do **NOT** cover the screen with an opaque solid canvas (`#F0F1F3` / `#000000`). Match `search_view_window_mask` (`#00000000` Light / `#B3000000` Dark; for readable frosted glass contrast over busy web pages, pair `0x22000000` Light / `0x78000000` Dark backdrop scrim + optional subtle `10–14.dp` page blur).
    - Separate into **detached floating COUI glass islands**: (1) top **`40–44.dp`** COUI glass search input capsule (`16.dp` margins, single-line scrolling input + trailing `×` clear pill); (2) **`10.dp` open breathing gap** showing the underlying page; (3) **`20–24.dp` continuous squircle floating COUI glass suggestions card** (`16.dp` margins, translucent `#D6FFFFFF` Light / `#C41C1C20` Dark + `0.65.dp` contour stroke `#14000000` Light / `#22FFFFFF` Dark + `SurfaceControl` blur slot over `SurfaceView`, `1px` `16.dp`-inset dividers between clickable rows, max height bounded cleanly above `WindowInsets.ime()`). Tapping outside the card or pressing Back dismisses focus cleanly.
  - **Ambient shadow:** HWUI may ignore `BlurMaskFilter` on hardware canvases. Rasterize the shadow **once per capsule size** into an `ALPHA_8` bitmap with a software `Canvas` (`13.dp` blur, `5.dp` side inset), then blit it tinted at ≈`#18` alpha, offset `3.5.dp` down, after `canvas.clipOutPath(capsule)` so it never darkens the translucent glass. Do not use View elevation shadows under translucent glass.
  - **Strip host chrome behind the capsule:** host-drawn location-bar backgrounds, clips to an inset background rect, theme-colour toolbar fills, hairlines and compositor-side toolbar colours. Remove them at the draw call when the host re-animates their alpha. Audit every descendant of the capsule for opaque backgrounds (keep `RippleDrawable`s).
  - **Hosting rules learned the hard way:**
    - Host the header glass in your **own non-clickable child view**, never in a background the host keeps resetting (`setBackground(null)` churn = flicker + re-installs).
    - Append that view **last** with `translationZ = -1` rather than inserting at index 0, because hosts address children by index.
    - Make `onMeasure` report `0` on the `AT_MOST` pass and take the exact size on the `EXACTLY` re-measure, so it never grows a wrap-content container.
    - Hide host buttons with an **invertible** `scale = 0.001f`, not `0f`: a scale-0 matrix makes hit-testing fall back to layout bounds, and invisible buttons then swallow taps on the capsule.
    - Fade the capsule and shadow with the host's location-bar alpha (e.g. an NTP with its own search box).
- **120fps Thermal & CPU Hygiene (Zero Per-Frame Churn):**
  - Allocate `SurfaceControl.Transaction` **lazily** only when crop, visibility, corner radius, or blur radius actually change — never create+close a JNI transaction on steady-state scroll frames.
  - Cache `LinearGradient` specular sheen and rim shaders by `(width, height, isDark)` instead of allocating inside `onDraw()`.
  - Cache `SurfaceView` lookups (`<= 2Hz` rescan) and throttle non-urgent toolbar/view-tree styling walks (`<= 12Hz`).
- **3-Piece Floating Bottom Nav Bar (`58.dp` height, `16.dp` horizontal margin, `12.dp` gaps):**
  - Left detached `58.dp` glass circle (`Back`, `23.5.dp` stock `coui_back_arrow_normal` `2.15.dp` stroke), center frosted capsule (`Search`, `Home`, `Tabs` — `22.dp` geometric icons, filled negative-space `#141414` active icon + bold label, outline `#555555` inactive icons, zero resting pill blob), right detached `58.dp` glass circle (`Menu`, `22.5.dp` 3-bar icon).
  - Glass surface over live `SurfaceControl` blur: `#86FFFFFF` Light / `#781E1E22` Dark + `0.65.dp` outer contour (`#18000000` / `#26FFFFFF`) + `1.05.dp` inner specular rim (`#FFFFFFFF`).
- **Bottom-Right Anchored Flyout Card & Anti-White-Box Shadow Rule:** `232.dp` wide, `20.dp` squircle, `#74FFFFFF`–`#96FFFFFF` Light / `#8A1E1E22` Dark over `13.dp` `SurfaceControl` blur, anchored directly above the right `Menu` circle (`pivotX = cardW * 0.88f, pivotY = cardH`, Rive/RK4 spring open & close). **CRITICAL:** Never use `View.setElevation()` + `outline.setAlpha(1.0f)` on a translucent frosted glass card! HWUI assumes an opaque occluder (`kTransparentOccluder=false`) and cuts out a sharp 90°-cornered rectangle from the shadow mesh while casting shadow penumbra across the translucent rim (`cornerRadius + umbraInset`), creating a visible brighter inner white box inside the rounded card. Always set `elevation = 0f`, `outline.setAlpha(0f)`, and draw a cached `ALPHA_8` diffuse shadow bitmap in the overlay parent strictly **outside** `canvas.clipOutPath(cardSquirclePath)`. Also force `blurController.update()` on animation settle (`scale = 1.0f`) so the `SurfaceControl` crop locks pixel-exact.
- **`QWEA0/Liquid-Glass-Android` V2 Optical & API 36+ AGSL Runtime Effects (`GlassRuntimeEffects.kt`, `HardwareBackdropBlur.kt`):**
  - **Along-Normal RGB Dispersion:** Apply channel offsets strictly along `normalize(baseDisplacement)` (`coord + base + dir * channelOffsets.{x,y,z}`), never as a scalar added to `float2` (which causes 45° diagonal fringing).
  - **Highlight-Protected Vibrancy (`RuntimeColorFilter`, API 36+):** Unpremultiply (`c / a`), attenuate saturation boost by `room * hl` (`room = 1 - smoothstep(0.2, 0.85, satNow)`, `hl = 1 - smoothstep(0.75, 0.98, lum)`), and premultiply (`outC * a`) so bright highlights never clip/wash out.
  - **Luminance-Adaptive Single-Pass Specular Rim (`RuntimeXfermode`, API 36+):** Fuse Screen + Overlay + bright-backdrop fallback (`smoothstep(0.72, 0.95, lum)` transitions invisible white rims on bright backgrounds to a subtle `0.22 * sa` darkening contour).
  - **Zero Idle GPU Rebuilds & Single-Level Capture:** Quantize shader uniforms (`0.005` / `0.5px` / `0.01`) and hide sibling glass views during `BackdropCapture` so glass never recursively samples glass.
- **`MiToverG422/ONextBox` 3-Tier Glass Profiles & Native `OplusBlurParam` Hooks (`LiquidGlassShader.kt`, `SoftLightGlassShader.kt`, `SoftLightNativeBlurPass.kt`):**
  - **3 Optical Tiers:** `SOFT` (diffused frosted lens), `REFRACTION` (SDF bevel + rotated 4-tap blur), and `LIQUID` (convex squircle `pow(1 - (1 - x)^4, 0.25)` Snell refraction + CIELAB specular lobe + 4-tap edge AA + rotated 6×6 Gaussian/tent sampling).
  - **Low-Power Thermal Cap:** Cap blur radius at `min(radius * 0.5, 6.dp)` and downgrade 6×6 backdrop sampling to 4-tap cross when low-power mode is active.
  - **Native `OplusBlurParam` 18-Float Preservation:** When modifying SurfaceFlinger `OplusBlurManager.setBackgroundBlurRadius(..., OplusBlurParam)` via `toFloatArray()`/`fromFloatArray()`, preserve mirror (`[1]=2f`), zoom (`[2]`), and smooth-corner (`[16]=2f`) fields while tuning `[0]=3f` (`QUALITY_KAWASE`) and `[8..11]` (mixColor RGBA).
- **ColorOS 17 Root Settings Large Title & Persistent Search (`suqi8/coui` `TopAppBar.kt` / `TopAppBarSearch.kt`):**
  - Root Settings renders the `40.dp` circular Liquid Glass back button top-left below the status bar, drops the `"Settings"` title below it as a large **`32–34.sp` Bold/SemiBold** heading (`expandedTitleGravity = start|bottom`), and sits the **`40–42.dp` white/dark-card capsule search bar** (`16.dp` margins, Fluent `search-24-regular`, `"Search"`, zero mic) directly below. Subpages switch back to compact `20.sp` Medium inline title next to the back button while keeping the search pill persistently visible without snap-out/snap-in transitions, computing every subpage's `RecyclerView`/`ListView`/`ScrollView` `paddingTop` dynamically from `searchBox.bottom + 12.dp`.
- **Scroll-Driven Auto-Hide Floating Liquid Glass Top & Bottom Bars (`EchoMusicApp/Echo-Music` Pattern):**
  - **Directional Scroll Hysteresis (`50.dp` threshold):** Track accumulated vertical scroll delta and **reset immediately to `0`** whenever scroll direction reverses. Hide BOTH the floating top bar and floating bottom Liquid Glass dock once continuous downward scroll exceeds **`50.dp`** (or `min(50.dp, headerHeight * 0.42)` when driven by Chromium `BrowserControlsManager` top-control offsets). Restore BOTH immediately when upward scroll exceeds `50.dp`, when returning to scroll-top (`offset >= -2px`), or when entering non-scrolling surfaces (URL focus, NTP, Tab Switcher, open flyout menu).
  - **Animation Tokens & Slide Distances (from `Echo-Music` `FloatingTabBar.kt` / `MainActivity.kt`):**
    - **Show / Restore Spring:** `spring(dampingRatio = 0.9f, stiffness = 500f)` (crisp near-critical settle over `~340ms` with minimal overshoot).
    - **Hide Ease:** `280ms` `DecelerateInterpolator(1.6f)` (or same `spring(0.9f, 500f)` in Compose `animateDpAsState`).
    - **Bottom Bar Slide Distance:** `translationY = +(barHeight + bottomNavInset + 8.dp)` (add `+8.dp` shadow clearance so caustic shadow & blur clear screen bounds cleanly).
    - **Top Header Slide Distance:** `translationY = -(headerHeight + 12.dp)` so the header + status-bar frost slide completely above `y = 0` with **zero half-offset collision** with status bar icons.
  - **Synchronized `SurfaceControl` Hardware Blur Hiding:** Update `SurfaceViewBlurController` on every animation frame (`onAnimationUpdate` + `OnPreDrawListener`) so all `SurfaceControl` effect layers (`SLOT_ADDRESS_BAR`, `SLOT_LEFT`, `SLOT_CENTER`, `SLOT_RIGHT`) track the sliding glass bounds at 120fps and automatically call `tx.setVisibility(layer, false)` as soon as `crop` exits the `SurfaceView` bounds (zero orphan blur halos).
  - **Website `theme-color` Isolation (Browsers / WebViews):** Never allow webpage `<meta name="theme-color">` to override URL emphasis spans or `APPEARANCE_LIGHT_STATUS_BARS` on a frosted Liquid Glass header; lock both strictly to the host app's Light/Dark theme while keeping `EdgeToEdgeBaseLayout` status-bar fill paint `Color.TRANSPARENT`.

When floating a 3-piece ColorOS 17 Liquid Glass bottom bar or flyout menu over a **`SurfaceView`** (Chromium `CompositorView`, ExoPlayer/Media3 video, camera preview, or MapView), HWUI's window-canvas `RenderEffect` / `OplusViewBackgroundRenderEffect` only samples the transparent hole punched by `SurfaceView`, turning the glass muddy gray with zero blur.

1. **SurfaceFlinger Effect Layer Blur — Calibrated Luminous Clarity (Android 12+ / API 31+):**
   - For each floating glass piece (`leftCircle`, `centerPill`, `rightCircle`, `flyoutCard`, and floating top `addressBarPill`) and each live `SurfaceView` in the window, create a child `SurfaceControl` effect layer (`SurfaceControl.Builder().setParent(sv.surfaceControl)` + `setEffectLayer()`).
   - On `ViewTreeObserver.OnPreDrawListener`, compute each piece's window bounds relative to `sv` (compensating for accumulated view `scaleX`/`scaleY`) and commit `setCrop`, `setCornerRadius`, **`setBackgroundBlurRadius(dp(10..11))`** for floating nav bars & top address bars (`dp(13)` for flyout cards — tighter than `22dp` so colors and shapes underneath remain softly legible and vibrant instead of turning into pale murky fog!), `setLayer(2 + slot)`, and `setVisibility(true)` via `rootSurfaceControl.applyTransactionOnDraw(tx)` only when dirty.
   - Draw luminous translucent frosted glass tint on top inside the Activity window (**`0x86FFFFFF` Light / `0x781E1E22` Dark** for nav circles, center pill, and top address bar pill; `0xC4FFFFFF` Light / `0xC6202024` Dark for flyout menu cards) + subtle top-to-bottom sheen + `0.65dp` outer hairline contour (`0x18000000` Light / `0x26FFFFFF` Dark) + `1.05dp` bright inner specular rim (`0xFFFFFFFF` Light / `0x76FFFFFF` Dark) + diffuse `10–12.dp` elevation shadow (`spotShadowColor = 0x38000000`).
   - **Floating Progressive-Blur Top Address Bar Over Scrolling Content:** Make the toolbar container (`control_container`, `toolbar_container`, `ToolbarPhone`) transparent (`setBackground(null)`), hide top/bottom hairlines, apply the luminous translucent glass pill drawable to `location_bar` (zero opaque child backgrounds, pixel-exact vertical centering with OplusSans `sys-sans-en` / `sans-serif`), and render **progressive bottom-to-top `SurfaceControl` blur (`0%` `14.dp` below capsule ramping via `1 - (1 - t)^3` to `~50%` at `y = 0`) + translucent gradient (`0% -> ~30%` Light / `0% -> ~44%` Dark)**. Drive scroll auto-hide cleanly (`translationY = -(headerHeight + 12.dp)` on downward scroll, crisp spring reveal on upward scroll) while syncing `SurfaceControl` blur bands at 120fps.
2. **Active Tab Visual Grammar & `22–24dp` ColorOS 17 Nav Icon Scale (Gallery / File Manager Parity):**
   - Use `58.dp` floating capsules & detached `58.dp` side circles holding generous **`22–24.dp`** geometric icons (`1.95–2.15.dp` rounded stroke; `23.5.dp` stock `coui_back_arrow_normal` in left circle, `22.5.dp` 3-bar menu in right circle).
   - Never leave a permanent opaque circle/pill behind the selected tab at rest (`dropletAlpha = 0f`).
   - Selected item = **bold filled/negative-space `#141414` icon + bold `#141414` label** (`#FAFFFFFF` Dark; e.g., thick-bezel hollow-lens Search, rounded-roof solid Home with horizontal pill door cutout, layered rounded-card Tabs with `+` cutout). Unselected items = **crisp `1.95.dp` outline `#555555` icon + regular label** (`#A8FFFFFF` Dark).
   - Animate the frosted glass droplet strictly during active press/horizontal drag and fade it cleanly back to `0f` on release.
3. **Bottom-Right Anchored ColorOS 17 Glass Flyout Menu:**
   - Render a `232.dp`-wide `20.dp` squircle frosted glass card (`0xC4FFFFFF` Light / `0xC6202024` Dark + dedicated `13.dp` `SurfaceControl` blur slot) positioned `10.dp` above the detached bottom-right `Menu` circle (`16.dp` end margin).

---

## 7. `COUI-Kit` Floating Popup & Long-Press Context Menu Blueprint (`com.itos.coui.menu`)

Directly synthesized from `ItosEO/COUI-Kit` (`Menu.kt`, `CouiMenuStyle.kt`, `CouiMenuMotion.kt`, `CouiShadow.kt`, `CouiMenuEdge.kt`):

### 7.1 Physical Geometry, Surface & Spacing
- **Outer Container:** `CouiShape(28.dp)` (`28.dp` continuous squircle corners), `CouiMenuContentVerticalPadding = 8.dp`, `widthIn(min = 160.dp, max = 256.dp)` for compact dropdowns (expand to `280.dp–312.dp` when hosting a media/image preview header in long-press context menus).
- **Matte / Elevated Surface & Hairline Contour (Light & Dark):**
  - **Light:** `#FFFFFF` (or `#FBFBFD`) container, `1px`–`0.75.dp` `#14000000` hairline border, `CouiShadowDefaults.menu(dark = false)` (`color=#30000000`, `12.dp` diffuse shadow on API <34 or View `ALPHA_8` drop shadow).
  - **Dark:** `#242426`–`#333333` matte elevated surface, `1px`–`0.75.dp` `#1FFFFFFF` hairline border, `CouiShadowDefaults.menu(dark = true)` (`color=#96000000`). **Zero** glossy bevel rims or Material You wallpaper tinting (`themeTint = Color.Transparent`).
- **Menu Rows (`CouiMenuItem`):**
  - `minHeight = 40.dp–46.dp`, outer row highlight inset `horizontal = 8.dp, vertical = 1.5.dp`, inner content padding `horizontal = 12.dp, vertical = 8.dp` (yielding `20.dp` visual left/right text margin).
  - **Leading Icon:** `20.dp` crisp vector (`CouiIcons` or Fluent 24-regular `VectorDrawable`), `12.dp` horizontal gap to label, tinted to `onSurface` (`#E6000000` Light / `#E6FFFFFF` Dark; `0.38f` alpha when disabled).
  - **Label:** `14.sp–15.sp` `FontWeight.Medium`, `lineHeight = 20.sp`, `letterSpacing = 0.1.sp`, single-line ellipsis.
  - **Row Press State:** Rounded pill highlight (`CouiShape(12.dp..14.dp)` or `CouiMenuDefaults.itemShape`), `#0F000000` Light / `#16FFFFFF` Dark (zero rectangular Material ripple!).
  - **Group Divider:** `1.dp` hairline (`#14000000` Light / `#1FFFFFFF` Dark), `CouiMenuDividerGap = 5.dp` top & bottom spacing, inset `16.dp–20.dp` horizontally.
- **3-Channel Spring Open / Dismiss Motion (`CouiMenuMotion.kt`):**
  - **Open:** `scale` `response=0.40f, bounce=0.20f` (`damping=0.80f, stiffness≈247`), `opacity` `response=0.27f, bounce=0f`, `path` `response=0.29f, bounce=0.13f` (cubic Bézier arc from touch anchor to panel center).
  - **Dismiss:** `scale` `response=0.21f, bounce=0f`, `opacity` `response=0.23f, bounce=0f`, `path` `response=0.26f, bounce=0f` (zero overshoot). Always keep the popup/dialog alive until exit animation finishes (`if (visible || motion.visible)`).
- **Android View / Dialog Context Menu Equivalent (e.g., Chromium `ContextMenuDialog`):**
  - Replace stock Material `ListView`/`LinearLayout` popup backgrounds with a `28.dp` rounded `GradientDrawable` (`#FFFFFF` + `1px` `#14000000` stroke Light / `#242426` + `1px` `#1FFFFFFF` stroke Dark), `8.dp` vertical container padding, `20.dp` leading Fluent `VectorDrawable` icons (`12.dp` end margin) per menu row, rounded `14.dp` state-list press selector, `1px` inset group dividers, soft `18.dp` elevation shadow (`outlineAmbientShadowColor`/`outlineSpotShadowColor` `#28000000` Light / `#80000000` Dark), and animate the popup container on attach/dismiss using `scaleX/Y 0.86f -> 1.0f` (`240ms`, `OvershootInterpolator(0.85f)`) + `alpha 0f -> 1f` (`160ms`, `DecelerateInterpolator(1.6f)`) + `translationY 10dp -> 0dp` on open, and `scaleX/Y -> 0.90f` + `alpha -> 0f` (`150ms`, `PathInterpolator(0.3f, 0f, 0.8f, 1f)`) on dismiss.

### 7.2 Dark Mode Matte Controls (`CouiSearchBarDefaults` & Homescreen Shortcuts)
- On `#000000` AMOLED screens without a live backdrop behind them, style search capsules (`surfaceHeight = 40.dp–48.dp`, `CouiCapsuleShape`, `20.dp` leading search icon) and circular shortcut buttons with **clean matte surfaces** (`#1E1E20` / `#242426`) and a subtle `1px`–`0.75.dp` `#1EFFFFFF` hairline border — **never** glossy bevel strokes, inner bright rims, or fake glass gradients.
   - Pivot open/close animations at `(cardWidth - 28.dp, cardHeight)` (directly from the `Menu` circle center): open `0.64 → 1.0` over `260ms` with `OvershootInterpolator(0.95f)`; close `1.0 → 0.76` over `170ms` with `DecelerateInterpolator(1.6f)`.
4. **R8-Safe Scroll-Under Settings Top-Bar Blur & Seamless Status Bar (View/XML Injection):**
   - When restyling an R8-obfuscated Material `CoordinatorLayout` + `AppBarLayout` Settings screen into ColorOS 17:
     - Clear `AppBarLayout`'s `statusBarForeground` `Drawable` and `CoordinatorLayout`'s `mStatusBarBackground` `Drawable` (inspect obfuscated fields if needed) + set `appBar.setWillNotDraw(true)` so Material's `colorSurfaceContainer` (`#E6E8F0`) cannot tint the top status bar strip.
     - Replace `FragmentContainerView`'s `CoordinatorLayout.LayoutParams` with a fresh `(MATCH_PARENT, MATCH_PARENT)` instance to cleanly drop `AppBarLayout$ScrollingViewBehavior` so preference cards scroll to `y = 0` directly behind a `0.5x` `RenderNode` + Gaussian blur + AGSL vertical smoothstep feather overlay (`CouiTopProgressiveBlurView`) and floating `40.dp` Liquid Glass circular back button.

---

## 7. Dialogs, Loading Dialogs & Bottom Sheets

- **Dialogs:** `24.dp`–`28.dp` continuous squircle corners, `20.dp`–`24.dp` content padding, two horizontal pill buttons (`ContinuousCapsule`, `minHeight = 46.dp`) that auto-stack vertically when 3 actions or long localized labels are present.
- **Loading Dialog:** Non-dismissible `24.dp` continuous squircle card with COUI indeterminate spinner and a concise title + subtitle.
- **Bottom Sheets:** `28.dp` continuous top corners, `#FFFFFF` (Light) / `#1C1C1E` (Dark) fill over `#33000000` / `#99000000` scrim, `navigationBars` + `ime` bottom padding.
