# Slipstream — UI Layout Style & WPF Component Design

> Design specification derived from the Claude Design prototype **`Slipstream.dc.html`**
> (project `a5001894-95aa-4ed4-8a43-f0d93735c12c`).
> This is the visual/interaction reference for the future **`DM.Desktop`** (WPF) project.
> No XAML is produced here — this document is the contract the XAML will implement.

---

## 1. Overview

**Slipstream** is the desktop shell for the segmented download accelerator. It is a
**dark-themed, chromeless desktop app** with a fixed reference size of **1180 × 760**
(min sensible size ~980 × 640). The window is a single rounded panel with a custom
title bar; there is no OS chrome in the prototype.

The shell is **title bar + body**, where the body is a **236 px navigation rail** and a
**content region** that swaps between three screens:

| Screen | Purpose |
| --- | --- |
| **Downloads** | The library. List of jobs (3 layout modes) + a per-job detail view + empty state. |
| **Queues & Scheduler** | Named queues with concurrency, a scheduler card, and a bandwidth-schedule card. |
| **Settings** | Acceleration engine, speed limits, organization, and file-type category rules. |

The differentiating visual is the **segment map**: every download renders its
per-connection byte ranges as a row of small colored fill bars, so the multi-threaded
engine is visible at a glance.

---

## 2. Design Tokens

### 2.1 Color palette

The prototype uses `oklch()` throughout. WPF has **no oklch support**, so the table below
gives **approximate sRGB hex** values. Treat the hex as a starting point and fine-tune
against the live prototype; keep the oklch original in a comment for reference.

**Surfaces & structure**

| Token | oklch / rgba source | sRGB approx | Usage |
| --- | --- | --- | --- |
| `WindowBackdrop` | radial `#2b2f3e → #1b1c21 → #121215` | gradient | Outside the app panel |
| `AppShell` | `#1b1b1e` | `#1B1B1E` | Window panel background |
| `ContentBg` | `#1c1c1f` | `#1C1C1F` | Content region background |
| `TitleBarBg` | `rgba(255,255,255,0.022)` | `#1F1F22` | Title bar strip |
| `NavBg` | `rgba(255,255,255,0.014)` | `#1D1D20` | Nav rail background |
| `PanelBg` | `rgba(255,255,255,0.025)` | `#212124` | Cards / panels |
| `PanelBgInset` | `rgba(0,0,0,0.22–0.25)` | `#131315` | Inputs, segment track, inset rows |
| `HoverOverlay` | `rgba(255,255,255,0.05–0.09)` | overlay | Row/button hover |
| `BorderSubtle` | `rgba(255,255,255,0.05–0.06)` | `#2A2A2E` | Panel & divider borders |
| `BorderStrong` | `rgba(255,255,255,0.09–0.12)` | `#33333A` | Buttons, focused edges |

**Text tiers** (all white with opacity)

| Token | Value | sRGB approx |
| --- | --- | --- |
| `TextPrimary` | `#f2f2f4` | `#F2F2F4` |
| `TextSecondary` | `rgba(255,255,255,0.46–0.55)` | `#9A9A9E` |
| `TextTertiary` | `rgba(255,255,255,0.30–0.40)` | `#6A6A6E` |
| `TextDisabled` | `rgba(255,255,255,0.35)` | `#5C5C60` |

**Accent** (hue is user-configurable 200–330; default **250 / blue**)

| Token | oklch (hue 250) | sRGB approx |
| --- | --- | --- |
| `Accent` | `oklch(0.70 0.16 250)` | `#4A7BD6` |
| `AccentBright` | `oklch(0.81 0.15 250)` | `#6F9BF0` |
| `AccentDim` | `oklch(0.70 0.16 250 / 0.16)` | `#4A7BD629` (16% alpha) |
| `AccentSoft` | `oklch(0.70 0.16 250 / 0.30)` | `#4A7BD64D` (30% alpha) |

> Because accent hue is a theme knob, generate the four accent brushes at runtime from a
> single hue value (see §5, `AccentPalette`). If runtime oklch→sRGB conversion is too much,
> ship a handful of precomputed hue presets.

**Status colors**

| State | oklch | sRGB approx | Where |
| --- | --- | --- | --- |
| Downloading | = `AccentBright` | `#6F9BF0` | Progress %, active text |
| Completed | `oklch(0.78 0.14 155)` | `#34C98A` (green) | Done items, Accept-Ranges OK |
| Paused | `oklch(0.80 0.12 80)` | `#E0B84F` (amber) | Paused items |
| Queued | `rgba(255,255,255,0.45)` | `#737377` (gray) | Queued items |
| Destructive | `#c42b1c` | `#C42B1C` (red) | Close/remove hover, delete chip |

**Segment / connection palette** (12 colors, cycled by connection index `idx % 12`)

| # | oklch | sRGB approx |
| --- | --- | --- |
| 0 | `0.72 0.15 250` | `#5585DD` |
| 1 | `0.75 0.14 205` | `#3AA9C9` |
| 2 | `0.76 0.14 165` | `#2FC199` |
| 3 | `0.73 0.15 300` | `#A274E0` |
| 4 | `0.79 0.13 90` | `#B7BD4F` |
| 5 | `0.74 0.15 25` | `#E07665` |
| 6 | `0.73 0.15 280` | `#8A7AE0` |
| 7 | `0.76 0.14 140` | `#4CBF6E` |
| 8 | `0.75 0.14 230` | `#4A9BD6` |
| 9 | `0.78 0.13 60` | `#D9A24F` |
| 10 | `0.74 0.15 320` | `#D074C0` |
| 11 | `0.76 0.14 185` | `#2FC1B5` |

### 2.2 Typography

| Role | Family | Notes |
| --- | --- | --- |
| Body / UI | **Segoe UI** (fallback `Segoe UI Variable Text`, system-ui) | Built into Windows |
| Numeric / mono data | **JetBrains Mono** (400/500/600) | Bundle as an app font resource; used for sizes, speeds, byte ranges, ETags, times, %, paths |
| Icons | **Material Symbols Rounded** | Bundle the font **or** map glyphs → Segoe Fluent Icons (see §7) |

**Type scale observed** (px → use as DIP): 34 (hero %), 30 (throughput), 24 (card %),
18 (empty title), 15 (screen title / detail name), 13.5 (body), 12.5 (secondary body),
12 (labels), 11–11.5 (meta), 10.5 (uppercase section eyebrows). Uppercase eyebrows use
`letter-spacing ≈ 0.6px`, `font-weight 600`.

### 2.3 Radii, spacing, elevation

| Token | Value |
| --- | --- |
| `RadiusWindow` | 11 |
| `RadiusPanel` | 12 |
| `RadiusCard` | 13 |
| `RadiusControl` | 7–8 (buttons, inputs, toggle segments) |
| `RadiusChip` | 6 |
| `RadiusPill` | 20 (status pills) |
| `RadiusBarSeg` | 2–3 (segment fills) |
| `SpacingUnit` | 4 base; common gaps 6/8/10/12/14/18/22 |
| `PanelPadding` | 16–20 |
| `WindowShadow` | `0 44px 110px rgba(0,0,0,0.62)` (outer drop shadow) |

### 2.4 Gradients

- **Accent button / brand chip**: linear `150°`, `AccentBright → Accent`.
- **Speed-graph area fill**: vertical, `Accent @ 0.42α → Accent @ 0α`.
- **Segment fill gloss**: vertical `rgba(255,255,255,0.25) → transparent` at ~45%.
- **Window backdrop**: radial at `18% -5%`, `#2b2f3e → #1b1c21 → #121215`.

---

## 3. Layout Skeleton

```
┌───────────────────────────────────────────────────────────────────────┐  ← Window (RadiusWindow, WindowShadow)
│ [⚡] Slipstream   Download Accelerator            [ – ] [ ▢ ] [ ✕ ]     │  Title bar  h=42
├───────────────┬───────────────────────────────────────────────────────┤
│ NAV  w=236    │  CONTENT (screen swaps here)                            │
│               │                                                         │
│ [+ New down.] │                                                         │
│               │                                                         │
│ LIBRARY       │                                                         │
│ ▸ Downloads 4 │                                                         │
│ ▸ Queues…     │                                                         │
│               │                                                         │
│ (spacer)      │                                                         │
│               │                                                         │
│ ┌ disk card ┐ │                                                         │
│ └───────────┘ │                                                         │
│ ▸ Settings    │                                                         │
└───────────────┴───────────────────────────────────────────────────────┘
```

- **Title bar (h=42):** brand cluster left (24px gradient rounded icon w/ `bolt` glyph,
  "Slipstream" 13px/600, "Download Accelerator" 12px tertiary); window buttons right
  (46px wide each; `remove` / `check_box_outline_blank` / `close`; close hovers `#C42B1C`).
- **Nav rail (w=236, padding 12, gap 4):**
  - Primary **New download** button (gradient, full width, h=38).
  - `LIBRARY` eyebrow.
  - Nav items **Downloads** (trailing mono active-count) and **Queues & Scheduler**.
    Active item = `AccentDim` bg, `TextPrimary` fg, 3px left accent bar; inactive =
    transparent, hover `HoverOverlay`.
  - Flexible spacer.
  - **Disk-usage card** ("Default folder" / "412 GB free" + 38% accent progress bar).
  - **Settings** nav item (same style, pinned to bottom).

---

## 4. Screens

### 4.1 Downloads — List mode

**Command bar (h=54):** `Pause all` · `Resume all` · `Clear` (outlined buttons with
leading glyphs) │ divider │ **filter** segmented control `All / Active / Completed`
│ spacer │ **layout** segmented control `rows / compact / cards`
(`view_agenda` / `reorder` / `grid_view` icons).

**Speed strip:** left block — `TOTAL THROUGHPUT` eyebrow, big mono value (30px, accent),
sub-line `N active · N queued · N done`. Right — **speed graph** (SVG in prototype):
area path + line path, top-right overlay `peak X · Y cap`. Toggle via `showSpeedGraph`.

**List region — three layouts:**

- **A · Rows** (default) — vertical stack of cards (radius 11, PanelBg). Each: 42px icon
  tile → main column (name + right-aligned % in status color; **segment bar** = thin 8px
  track of per-connection fills; meta line `size · N conn` left, `speed · ETA right`) →
  action buttons (pause **or** resume, `tune`, `close`).
- **B · Compact** — table. Columns: `30 icon | 1fr name | 96 size | 150 progress | 96 speed | 80 ETA | 60 actions`. Progress cell = segmented mini-bar + right-aligned %. Whole row is clickable → opens detail; row hover overlay.
- **C · Cards** — 2-column `UniformGrid`. Each card (radius 13): header (36px icon + name + `cat · N conn` + `tune`), tall **segment map** (34px, inset track), footer (big % + size left, speed + `ETA` right).

**Empty state:** centered 128px dashed rounded box (hatched bg) w/ `download_for_offline`
glyph, "No downloads yet" + helper copy, then `New download` (gradient) + `Paste URL`
(outlined) buttons.

### 4.2 Downloads — Detail mode

**Header:** back button (`arrow_back`) → 38px icon tile → title (name + mono
`protocol · N conn · category`) → `Pause`/`Resume` + `folder_open`.

**Left column:**
- **Segment map panel:** eyebrow `SEGMENT MAP`, sub `done of total · N connections live`,
  big % (34px accent) right; the **large segment bar** (46px, inset track, per-connection
  fills with gloss overlay); byte-offset axis `0 … total`.
- **Connections table:** columns `48 # | 1fr byte range | 110 downloaded | 120 speed | 90 state`.
  Row: color dot + index, mono byte range, downloaded, a speed mini-bar, and state text
  (`pulling` accent / `done` green / `paused`/`idle` gray).

**Right column (w=300, stacked cards):**
- **Transfer** — Speed (accent), ETA, Connections, Size.
- **Source** — URL (mono, wrapped), Accept-Ranges (green when `bytes`), ETag (mono).
- **Save to** — full destination path (mono, wrapped).

### 4.3 Queues & Scheduler

- Screen title bar (h=54, "Queues & Scheduler").
- **Queues list:** each row (radius 12): 38px accent-dim icon tile, name + mono meta,
  `Concurrency` label + big accent value, **status pill** (`Running` accent-dim /
  `Scheduled` neutral).
- **Two-column grid:**
  - **Scheduler card:** title + master **switch**; `Start at` / `Stop at` time fields
    (mono, inset); **Active days** = 7 day chips (`M T W T F S S`, active = accent bg / dark fg);
    `When all done → Shut down the computer` + switch.
  - **Bandwidth schedule card:** Daytime row (`light_mode`, "07:00–01:00", `12 MB/s`)
    / divider / Night row (`dark_mode`, "01:00–07:00", `Unlimited` green); footer info
    banner (accent-dim) about work-stealing.

### 4.4 Settings (max width 760)

- **Acceleration engine:** sliders `Max connections per download` (1–16),
  `Max connections per host` (1–16), `Minimum segment size` (1–32 MB, with helper text);
  switches `Dynamic segmentation (work-stealing)`, `HTTP/2 multiplexing`.
- **Speed limits:** switch `Global speed limit`; slider `Limit` (1–80 MB/s), dimmed when off.
- **Organization:** `Default download folder` (mono inset field); switches
  `Auto-categorize by file type`, `Verify checksum after download`.
- **File type categories:** list of category rows (32px icon tile, name, wrapped
  **extension chips** each with a remove ✕); add-rule row = `.[ext]` input →
  `arrow_forward` → category `<select>` → `Add rule` button.

---

## 5. WPF Component Design

### 5.1 Shell & structure

| Design element | WPF construct |
| --- | --- |
| Chromeless rounded window + shadow | `Window` `WindowStyle=None`, `AllowsTransparency=True` **or** `WindowChrome` (`GlassFrameThickness=0`, `CornerRadius`, `CaptionHeight=0`); outer `Border` with `CornerRadius=11` + `DropShadowEffect`. |
| Title bar drag | `WindowChrome.IsHitTestVisibleInChrome=True` on buttons; the bar itself is the caption drag area. |
| Min / Restore / Close | Three templated `Button`s; close `Style` sets hover `Background=#C42B1C`. Wire to `SystemCommands` (`MinimizeWindow`/`MaximizeWindow`/`RestoreWindow`/`CloseWindow`). |
| Overall layout | Root `Grid` rows `Auto,*`; body `Grid` columns `236,*`. |
| Screen switching | `ContentControl` + `DataTemplate` per view-model **or** a `TabControl` with a stripped template. Nav selection drives current VM. |

### 5.2 Navigation rail

| Element | WPF |
| --- | --- |
| Nav item list | `ListBox` (or grouped `RadioButton`s) with an `ItemContainerStyle` `ControlTemplate`: selected → `AccentDim` bg + 3px left accent `Border` bar; icon + label + optional trailing mono badge. |
| New download button | `Button` with gradient `Background` (150° `AccentBright→Accent`), rounded template. |
| Disk-usage card | `Border` (PanelBg) with a two-`TextBlock` header and a `ProgressBar` (or a `Grid` + accent `Rectangle`) at 38%. |

### 5.3 Data-driven visuals

| Element | WPF |
| --- | --- |
| **Segment bar** (all sizes) | `ItemsControl` over `Segments`, `ItemsPanel = UniformGrid Rows=1` (equal-width columns). Each item: `Grid` track (`PanelBgInset`) with a fill `Border` whose `Width` binds to fill %, `Background` binds to the segment color. Use a `Grid` with `ColumnDefinition *` + a fill element, or an `IValueConverter` from `fillPct` → width via `ActualWidth`. |
| **Segment fill gloss** | overlay `Border` with a top-down white→transparent `LinearGradientBrush`. |
| **Speed graph** | `Path`/`Polyline` inside a `Canvas` or `Viewbox`. Build `PointCollection` from the speed-history ring buffer; area = closed `Polygon` with the vertical accent gradient; line = `Polyline` stroke `AccentBright`. |
| **Connections table** | `ItemsControl`/`DataGrid` (headerless styled) with a `Grid` `DataTemplate` matching the column spec; state text color via a status→brush converter. |
| **Cards grid** | `ItemsControl`, `ItemsPanel = UniformGrid Columns=2`. |
| **Compact table** | `ItemsControl` with a shared-width `Grid` template (use `Grid.IsSharedSizeScope` + `SharedSizeGroup`, or fixed `ColumnDefinition`s). |

### 5.4 Controls & primitives

| Element | WPF |
| --- | --- |
| **Segmented control** (filter / layout) | Group of `RadioButton`s (`GroupName`) styled as flat pill toggles; checked → `#1C…` selected bg + `TextPrimary`. Host in a `Border` (`PanelBgInset`, padding 2). |
| **Toggle switch** | `ToggleButton` with a custom `ControlTemplate`: 42×23 rounded track + 19px `Ellipse` knob; `Checked` trigger animates `TranslateTransform` X (2→20) and track → `Accent`. |
| **Slider** | `Slider` with a themed `ControlTemplate` (accent track/thumb); value shown in a bound mono `TextBlock`. |
| **Status pill** | `Border` `CornerRadius=20` with bg/fg brushes from a status converter. |
| **Extension chip** | `Border` `CornerRadius=6` + mono `TextBlock` + remove `Button` (hover `#C42B1C`). |
| **Text/number fields** | `TextBox` themed to `PanelBgInset`, mono font, no visible border until focus. |
| **Category dropdown** | `ComboBox` themed dark. |
| **Icon** | `TextBlock` with the Material Symbols font `FontFamily` and the glyph name mapped to its codepoint (or a `PathIcon`/Segoe Fluent fallback — §7). Wrap as a small `IconText` `UserControl` or attached property. |

### 5.5 Theme resource organization

Put everything under `DM.Desktop/Themes/` merged into `App.xaml`:

```
Themes/
  Colors.xaml         SolidColorBrush + gradient resources for every §2.1 token
  Typography.xaml     FontFamily resources (Segoe UI, JetBrains Mono, Material Symbols) + text styles
  Metrics.xaml        radii (as CornerRadius), thickness, spacing doubles
  Controls.xaml       Styles/ControlTemplates: NavItem, PrimaryButton, IconButton,
                      ToggleSwitch, SegmentedToggle, StatusPill, Chip, Slider, Card, TextBox, ComboBox
  SegmentBar.xaml     ItemsControl style + fill templates + gloss
```

Reusable named styles to define: `PrimaryButtonStyle`, `IconButtonStyle`,
`CloseButtonStyle`, `NavItemStyle`, `SegmentedToggleStyle`, `ToggleSwitchStyle`,
`SliderDarkStyle`, `StatusPillStyle`, `ChipStyle`, `CardBorderStyle`,
`EyebrowTextStyle`, `MonoTextStyle`, `DarkTextBoxStyle`, `DarkComboBoxStyle`.

### 5.6 Accent palette generation

Expose accent hue (200–330) as a setting. Provide an `AccentPalette` helper that converts
`oklch(L C hue)` → sRGB and produces the four accent brushes (`Accent`, `AccentBright`,
`AccentDim`, `AccentSoft`) into a `ResourceDictionary` at startup / on change. Fallback:
ship precomputed presets for a few hues.

---

## 6. Data / View-Model Shapes

Mirror the prototype's model so the doc feeds straight into MVVM. These are **presentation**
shapes for `DM.Desktop` (the real domain lives in `DM.Domain`); they should be populated
from IPC/engine progress and exposed with `INotifyPropertyChanged` (or an MVVM toolkit).

```
DownloadItemVM
  Id            int
  Name          string
  Kind          enum { Iso, App, Video, Hls, Zip, Pdf, Image }   // → icon + category
  TotalBytes    long
  Status        enum { Downloading, Paused, Queued, Completed }
  Segments      ObservableCollection<SegmentVM>
  ETag          string
  // derived (computed): DownloadedBytes, Speed, Percent, Eta, StatusColor,
  //                     Icon, Category, Protocol, AcceptRanges, Url, SavePath,
  //                     IsDownloading, CanResume, ActiveConnections, ThreadsText

SegmentVM
  Start, End, Position   long
  Speed                  double (bytes/s)
  // derived: FillPercent, Color(index), RangeText, DownloadedText,
  //          SpeedText, StateText ("pulling"/"done"/"paused"/"idle"), StateColor

SettingsVM
  MaxConnections, PerHost   int (1–16)
  MinSegmentMb              int (1–32)
  LimitEnabled             bool
  LimitMbps                int (1–80)
  Concurrency              int
  WorkStealing, Http2Mux, AutoCategorize, VerifyChecksum,
  ScheduleEnabled, AutoShutdown   bool
  DefaultFolder            string
  CategoryRules            Dictionary<string, List<string>>   // category → extensions

QueueVM
  Name, Meta, Icon         string
  Concurrency              int
  Status                   enum { Running, Scheduled }

ShellVM
  CurrentScreen   enum { Downloads, Queues, Settings }
  SelectedId      int?          // non-null → detail mode
  Filter          enum { All, Active, Completed }
  Layout          enum { Rows, Compact, Cards }
  Items           ObservableCollection<DownloadItemVM>
  SpeedHistory    ring buffer<double>   // for the graph
  // derived: ActiveCount, QueuedCount, CompletedCount, TotalSpeed, Peak, FilteredList
```

**Formatting helpers** to port (from the prototype): `FmtBytes` (B/KB/MB/GB),
`FmtSpeed` (…/s), `FmtEta` (s / m s / h). Use these in converters or computed VM props.

**Live-progress note:** the prototype fakes a 200 ms `tick` that advances segment
positions, boosts as connections finish (the work-stealing tail effect), and pushes total
speed into the history buffer. In the real app this is replaced by engine progress events;
the VM just needs a periodic refresh to redraw the segment bars and graph.

---

## 7. Icon & Font Assets

**Material Symbols glyphs used** (name → purpose): `bolt` (brand), `remove`/
`check_box_outline_blank`/`close` (window), `add` (new/paste-flows), `download`
(Downloads nav), `schedule` (Queues nav), `settings`, `pause`/`play_arrow`, `tune`
(open detail), `folder_open`, `arrow_back`, `view_agenda`/`reorder`/`grid_view`
(layouts), `content_paste`, `download_for_offline` (empty), `inbox`/`movie`/`bedtime`
(queues), `light_mode`/`dark_mode` (bandwidth), `deployed_code`/`album`/`folder_zip`/
`description`/`image`/`live_tv`/`picture_as_pdf`/`folder` (categories & item kinds),
`arrow_forward`.

**Two options:**

1. **Bundle Material Symbols Rounded** (`.ttf`) as a resource and reference glyphs by
   codepoint — pixel-faithful to the prototype. Recommended for fidelity.
2. **Map to Segoe Fluent Icons** (ships with Windows 11) — no bundled font, but glyphs
   differ slightly. Suggested mapping:

| Material | Segoe Fluent (approx) |
| --- | --- |
| `bolt` | `` (Lightning) |
| `close` | `` |
| `remove` | `` |
| `check_box_outline_blank` | `` |
| `add` | `` |
| `download` / `download_for_offline` | `` |
| `pause` / `play_arrow` | `` / `` |
| `settings` | `` |
| `folder_open` / `folder` | `` / `` |
| `arrow_back` / `arrow_forward` | `` / `` |
| `grid_view` / `reorder` / `view_agenda` | `` / `` / `` |
| `content_paste` | `` |
| `movie` / `live_tv` | `` / `` |
| `folder_zip` | `` |
| `picture_as_pdf` / `description` | `` / `` |
| `image` | `` |

**Also bundle JetBrains Mono** (weights 400/500/600) — no system equivalent; used
everywhere numeric/mono data appears.

---

## 8. Fidelity Notes / Open Items

- **oklch → sRGB:** the hex values above are approximations. Verify against the live
  prototype (`render_preview`) and adjust, or implement runtime oklch conversion.
- **Custom vs. standard chrome:** prototype is fully custom. Standard WPF chrome is
  simpler and can be swapped in without affecting the rest of this spec.
- **Speed graph & segment fills** update at ~200 ms in the mock; drive them from real
  engine progress events in production and keep redraws lightweight.
