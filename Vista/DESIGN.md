---
name: Sovereign Shield Dark Core
colors:
  surface: '#0c1322'
  surface-dim: '#0c1322'
  surface-bright: '#323949'
  surface-container-lowest: '#070e1d'
  surface-container-low: '#141b2b'
  surface-container: '#191f2f'
  surface-container-high: '#232a3a'
  surface-container-highest: '#2e3545'
  on-surface: '#dce2f7'
  on-surface-variant: '#c2c6d6'
  inverse-surface: '#dce2f7'
  inverse-on-surface: '#293040'
  outline: '#8c909f'
  outline-variant: '#424754'
  surface-tint: '#adc6ff'
  primary: '#adc6ff'
  on-primary: '#002e6a'
  primary-container: '#4d8eff'
  on-primary-container: '#00285d'
  inverse-primary: '#005ac2'
  secondary: '#4edea3'
  on-secondary: '#003824'
  secondary-container: '#00a572'
  on-secondary-container: '#00311f'
  tertiary: '#ffb3ad'
  on-tertiary: '#68000a'
  tertiary-container: '#ff5451'
  on-tertiary-container: '#5c0008'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#d8e2ff'
  primary-fixed-dim: '#adc6ff'
  on-primary-fixed: '#001a42'
  on-primary-fixed-variant: '#004395'
  secondary-fixed: '#6ffbbe'
  secondary-fixed-dim: '#4edea3'
  on-secondary-fixed: '#002113'
  on-secondary-fixed-variant: '#005236'
  tertiary-fixed: '#ffdad7'
  tertiary-fixed-dim: '#ffb3ad'
  on-tertiary-fixed: '#410004'
  on-tertiary-fixed-variant: '#930013'
  background: '#0c1322'
  on-background: '#dce2f7'
  surface-variant: '#2e3545'
typography:
  display:
    fontFamily: Space Grotesk
    fontSize: 3rem
    fontWeight: '700'
    lineHeight: 3.5rem
  headline-lg:
    fontFamily: Space Grotesk
    fontSize: 2.25rem
    fontWeight: '600'
    lineHeight: 2.75rem
  headline-lg-mobile:
    fontFamily: Space Grotesk
    fontSize: 1.75rem
    fontWeight: '600'
    lineHeight: 2.25rem
  headline-md:
    fontFamily: Space Grotesk
    fontSize: 1.5rem
    fontWeight: '600'
    lineHeight: 2rem
  headline-sm:
    fontFamily: Space Grotesk
    fontSize: 1.25rem
    fontWeight: '600'
    lineHeight: 1.75rem
  body-lg:
    fontFamily: Geist
    fontSize: 1.125rem
    fontWeight: '400'
    lineHeight: 1.75rem
  body-md:
    fontFamily: Geist
    fontSize: 0.9375rem
    fontWeight: '400'
    lineHeight: 1.5rem
  body-sm:
    fontFamily: Geist
    fontSize: 0.8125rem
    fontWeight: '400'
    lineHeight: 1.25rem
  label-md:
    fontFamily: JetBrains Mono
    fontSize: 0.8125rem
    fontWeight: '500'
    lineHeight: 1.25rem
  label-sm:
    fontFamily: JetBrains Mono
    fontSize: 0.6875rem
    fontWeight: '500'
    lineHeight: 1rem
  code-inline:
    fontFamily: JetBrains Mono
    fontSize: 0.8125rem
    fontWeight: '400'
    lineHeight: 1.25rem
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  gutter: 1.5rem
  gutter-mobile: 1rem
  margin: 2rem
  margin-mobile: 1rem
  space-xs: 0.25rem
  space-sm: 0.5rem
  space-md: 1rem
  space-lg: 1.5rem
  space-xl: 2.5rem
---

## Brand & Style
This design system defines an authoritative, hyper-focused, and resilient visual language built specifically for mission-critical cybersecurity, threat intelligence, and enterprise Identity & Role-Based Access Control (RBAC). 

The emotional tone balances absolute operational reliability with surgical precision: calm under pressure, impenetrable, and uncompromisingly modern. The aesthetic merges technical minimalism with restrained high-performance instrumentation. Visual clutter is drastically eliminated to reduce cognitive fatigue during triage, forensic analysis, and privilege audit workflows. Structural clarity, subtle surface elevation, and deliberate luminous accents communicate system health, security perimeters, and active enforcement vectors.

## Colors
The color architecture relies on high-density contrast ratios optimized for low-light command centers and sustained operator focus.

- **Background Canvas & Base**: `#0B0F19` (Obsidian Deep) serves as the persistent root background canvas.
- **Surface Elevation Levels**:
  - `Surface-01` (`#111827`): Containers, primary sidebars, and structural content segments.
  - `Surface-02` (`#1E293B`): Elevated cards, modals, dropdown overlays, and interactive panels.
  - `Surface-03` (`#334155`): Hover surfaces, active segment highlights, and dividing boundaries.
- **Primary Accents (Electric & Sapphire Blue)**: `#3B82F6` and `#2563EB` denote focus vectors, authenticated sessions, interactive controls, and role policies.
- **Secondary Accents (Emerald Green)**: `#10B981` and `#059669` symbolize zero-trust compliance, verified identities, nominal telemetry, and active rules.
- **Tertiary Accents (Crimson Red)**: `#EF4444` and `#DC2626` strictly signal privilege breaches, unauthorized incursions, revoked roles, and critical policy violations.
- **Text & Foreground Ramps**: High-clarity white `#F8FAFC` for primary typography, muted slate `#94A3B8` for secondary/technical data, and `#64748B` for tertiary metadata.

## Typography
The typographic hierarchy merges engineered authority with immediate scanability:

- **Headlines & Structural Titles (`Space Grotesk`)**: Provides an exacting, architectural cadence across dashboard metrics, view headers, and policy hierarchy banners.
- **Body & Editorial (`Geist`)**: Delivers hyper-neutral, legible rendering across dense security data logs, IAM description attributes, and system notifications.
- **Technical & Identity Metadata (`JetBrains Mono`)**: Mandated for RBAC permissions strings, IP/CIDR blocks, cryptographic hashes, timestamps, role key tokens, and status pills to guarantee tabular figure alignment and rapid visual indexing.

## Layout & Spacing
The layout relies on a 12-column fluid grid system engineered for multi-monitor operations, security orchestration hubs, and dense desktop environments.

- **Breakpoints**:
  - `Mobile`: `< 768px` (4 columns, single-stack cards, collapsed drawer navigation).
  - `Tablet`: `768px - 1024px` (8 columns, persistent slim rail navigation).
  - `Desktop`: `> 1024px` (12 columns, fixed dual-rail hierarchy, multi-pane telemetry grids).
- **Rhythm**: All paddings and container bounds strictly adhere to an 8-point harmonic grid, using `space-xs` (4px) only for micro-alignments, tag badges, and status counters. Dense data arrays should maintain a compact vertical footprint without sacrificing touch or click targets.

## Elevation & Depth
Depth in this design system avoids soft organic drop shadows, relying instead on structural surface staging and razor-sharp border luminescence:

- **Tonal Layers**: Visual distance is created through monochromatic step-ups (`#0B0F19` base canvas $\rightarrow$ `#111827` main panels $\rightarrow$ `#1E293B` elevated cards and modals).
- **Ghost Outlines**: Every surface container features a crisp 1px stroke using `#1E293B` or an ultra-low opacity white border (`rgba(255, 255, 255, 0.08)`).
- **Security State Glows**: Floating alerts and active interactive controls leverage targeted ambient diffusion:
  - Focus/Active: `0 0 0 1px #3B82F6, 0 8px 24px -4px rgba(59, 130, 246, 0.25)`
  - Secure/Granted: `0 0 0 1px #10B981, 0 8px 24px -4px rgba(16, 185, 129, 0.20)`
  - Breach/Revoked: `0 0 0 1px #EF4444, 0 8px 24px -4px rgba(239, 68, 68, 0.25)`

## Shapes
To preserve an engineered, fortified aesthetic, the system embraces a tight, controlled corner radius (Soft - Level 1):

- Standard components (buttons, input fields, badges, tags) utilize `0.25rem` (4px).
- Cards, modal dialogues, and security perimeter containers utilize `0.5rem` (8px).
- Large dashboard viewports and master surfaces utilize `0.75rem` (12px).
- Fully circular elements are strictly reserved for avatar initials, radial status dots, and progress nodes.

## Components

- **Buttons**:
  - *Primary*: Solid `#2563EB` background with `#F8FAFC` label; transitions to `#3B82F6` with subtle blue glow on hover.
  - *Secondary*: Surface `#1E293B` with 1px border `rgba(255, 255, 255, 0.12)`, hover brightens border to `#3B82F6`.
  - *Danger*: `#DC2626` base with crimson diffusion, reserved exclusively for revoke permissions, delete credentials, and isolation triggers.
- **Chips & Status Tags**:
  - Compact padding (`0.25rem` vertical, `0.5rem` horizontal), set in `JetBrains Mono` label-sm.
  - Formatted with muted tinted backgrounds: Verified (`rgba(16, 185, 129, 0.1)` text `#10B981`), Blocked (`rgba(239, 68, 68, 0.1)` text `#EF4444`), Role Scope (`rgba(59, 130, 246, 0.1)` text `#60A5FA`).
- **Input Fields & Search**:
  - `#111827` fill, 1px border in `#334155`, text in `Geist`.
  - Focused state transitions border to `#3B82F6` accompanied by an inline monospaced hotkey indicator (e.g., `⌘K`).
- **Checkboxes & Radios**:
  - Geometric 16px squares with 2px radius; unchecked state has a `#334155` border against `#0B0F19`. Checked state transitions instantly to `#2563EB` fill with a sharp white checkmark.
- **Cards & Data Tables**:
  - Built on `#111827` with 1px `#1E293B` borders. Table header rows utilize `Surface-02` with uppercase `label-sm` column descriptors and zero vertical cell borders to maximize horizontal scanning speed.
- **RBAC Policy Matrix**:
  - Specialized component featuring high-density permission nodes, stateful toggles (Inherited, Explicit Allow, Explicit Deny), and instantaneous visual diff highlights.