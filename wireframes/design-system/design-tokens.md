# Design System - Smart Nutrition Assistant

**Version**: 1.0
**Date**: 2026-01-06
**Status**: Foundation Phase

---

## Design Philosophy

**Mid-Fidelity Approach**: Clean, functional wireframes focused on layout, hierarchy, and interaction patterns. Grayscale palette with single accent color for interactive elements.

**Mobile-First**: Optimized for 375-430px width (iPhone base sizes), with clear touch targets and thumb-reach zones.

**Platform-Adaptive**: Design works for both iOS and Android with Flutter implementation in mind.

---

## Color System

### Grayscale Palette
```css
--color-white: #FFFFFF;
--color-gray-50: #F9FAFB;
--color-gray-100: #F3F4F6;
--color-gray-200: #E5E7EB;
--color-gray-300: #D1D5DB;
--color-gray-400: #9CA3AF;
--color-gray-500: #6B7280;
--color-gray-600: #4B5563;
--color-gray-700: #374151;
--color-gray-800: #1F2937;
--color-gray-900: #111827;
--color-black: #000000;
```

### Accent Color (Interactive Elements)
```css
--color-primary: #3B82F6;      /* Blue - primary actions */
--color-primary-dark: #2563EB; /* Pressed state */
--color-primary-light: #DBEAFE; /* Background tint */
```

### Semantic Colors
```css
--color-success: #10B981;  /* Green - success states */
--color-warning: #F59E0B;  /* Amber - warnings */
--color-error: #EF4444;    /* Red - errors */
--color-info: #3B82F6;     /* Blue - informational */
```

---

## Typography Scale

### Font Family
```css
--font-primary: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
--font-mono: 'SF Mono', Monaco, monospace;
```

### Type Scale (8pt base)
```css
--text-xs: 12px;     /* Metadata, timestamps */
--text-sm: 14px;     /* Secondary text, captions */
--text-base: 16px;   /* Body text (PRIMARY) */
--text-lg: 18px;     /* Card titles, labels */
--text-xl: 20px;     /* Section headers */
--text-2xl: 24px;    /* Page titles */
--text-3xl: 28px;    /* Hero text */
```

### Font Weights
```css
--font-regular: 400;
--font-medium: 500;
--font-semibold: 600;
--font-bold: 700;
```

### Line Heights
```css
--leading-tight: 1.25;  /* Headings */
--leading-normal: 1.5;  /* Body text */
--leading-relaxed: 1.75; /* Captions */
```

---

## Spacing System (8pt Grid)

```css
--space-1: 4px;
--space-2: 8px;
--space-3: 12px;
--space-4: 16px;
--space-5: 20px;
--space-6: 24px;
--space-8: 32px;
--space-10: 40px;
--space-12: 48px;
--space-16: 64px;
```

### Common Patterns
- **Card padding**: `--space-4` (16px)
- **Screen margins**: `--space-4` (16px)
- **Section spacing**: `--space-6` (24px)
- **Component gap**: `--space-3` (12px)
- **List item height**: `--space-16` (64px)

---

## Border Radius

```css
--radius-sm: 4px;   /* Small elements */
--radius-md: 8px;   /* Buttons, inputs */
--radius-lg: 12px;  /* Cards */
--radius-xl: 16px;  /* Modals */
--radius-full: 9999px; /* Pills, badges */
```

---

## Shadows & Elevation

```css
--shadow-sm: 0 1px 2px rgba(0, 0, 0, 0.05);
--shadow-md: 0 4px 6px rgba(0, 0, 0, 0.1);
--shadow-lg: 0 10px 15px rgba(0, 0, 0, 0.1);
--shadow-xl: 0 20px 25px rgba(0, 0, 0, 0.15);
```

---

## Touch Targets

### Minimum Sizes (Accessibility)
- **Minimum touch target**: 44×44pt (iOS) / 48×48dp (Android)
- **Button height**: 48px minimum
- **Icon button**: 44×44px minimum
- **Tab bar item**: 48px height
- **List item**: 64px height (comfortable)

### Spacing Between Targets
- **Minimum gap**: 8px between interactive elements
- **Recommended gap**: 12-16px for critical actions

---

## Layout Constraints

### Screen Widths (Mobile)
```css
--screen-xs: 375px;  /* iPhone SE, smallest */
--screen-sm: 390px;  /* iPhone 15 base */
--screen-md: 414px;  /* iPhone Plus */
--screen-lg: 430px;  /* iPhone Pro Max */
```

### Safe Areas
- **Top safe area**: 44px (status bar) + 44px (nav bar) = 88px
- **Bottom safe area**: 34px (home indicator iOS) + 56px (tab bar) = 90px
- **Content viewport**: Screen height - 178px

### Z-Index Layers
```css
--z-base: 0;
--z-dropdown: 1000;
--z-sticky: 1020;
--z-fixed: 1030;
--z-modal-backdrop: 1040;
--z-modal: 1050;
--z-popover: 1060;
--z-tooltip: 1070;
```

---

## Animation & Transitions

### Duration
```css
--duration-fast: 150ms;
--duration-normal: 250ms;
--duration-slow: 350ms;
```

### Easing
```css
--ease-in: cubic-bezier(0.4, 0, 1, 1);
--ease-out: cubic-bezier(0, 0, 0.2, 1);
--ease-in-out: cubic-bezier(0.4, 0, 0.2, 1);
```

### Common Transitions
- **Button press**: `transform` 150ms ease-out
- **Modal enter**: `opacity` + `scale` 250ms ease-out
- **Page transition**: `translate` 350ms ease-in-out

---

## Component States

### Button States
1. **Default**: Normal appearance
2. **Hover** (web): Slight darkening
3. **Pressed**: Scale 0.95 + darker bg
4. **Disabled**: 40% opacity, no interaction
5. **Loading**: Spinner replaces text

### Input States
1. **Default**: Gray border
2. **Focused**: Blue border (2px)
3. **Filled**: Contains value
4. **Error**: Red border + error text
5. **Disabled**: Gray bg, no interaction

### Card States
1. **Default**: Static display
2. **Pressed**: Subtle scale + shadow
3. **Selected**: Blue border
4. **Loading**: Skeleton shimmer

---

## Accessibility Guidelines

### Color Contrast (WCAG AA)
- **Normal text**: ≥4.5:1 ratio
- **Large text** (18px+): ≥3:1 ratio
- **Interactive elements**: ≥3:1 against background

### Focus Indicators
- **Visible focus ring**: 2px blue outline
- **Offset**: 2px from element
- **Never remove**: `:focus` always visible

### Screen Reader Support
- All interactive elements labeled
- Semantic HTML structure
- Logical tab order
- State announcements (loading, error, success)

---

## Grid System

### Layout Grid (Optional)
- **Columns**: 4 columns (mobile)
- **Gutter**: 16px
- **Margin**: 16px

### Flexbox Patterns (Preferred)
- **Stack**: `flex-direction: column` with gap
- **Row**: `flex-direction: row` with gap
- **Center**: `align-items: center` + `justify-content: center`

---

## Icon System

### Icon Library
- **iOS**: SF Symbols (outline style)
- **Android**: Material Icons (outline variant)
- **Web**: Use consistent outline-style icon set

### Icon Sizes
```css
--icon-xs: 16px;
--icon-sm: 20px;
--icon-md: 24px;
--icon-lg: 32px;
--icon-xl: 40px;
```

### Common Icons
- **Home**: House outline
- **Map**: Location pin
- **Saved**: Heart outline
- **Profile**: Person outline
- **Search**: Magnifying glass
- **Filter**: Funnel
- **Close**: X mark
- **Back**: Chevron left
- **Forward**: Chevron right

---

## Data Visualization

### Match Score Badge
- **Shape**: Pill (rounded full)
- **Size**: 24px height
- **Colors**:
  - 90-100%: Green bg, dark green text
  - 70-89%: Blue bg, dark blue text
  - 50-69%: Amber bg, dark amber text
  - <50%: Gray bg, dark gray text

### Progress Bars
- **Height**: 8px
- **Border radius**: 4px
- **Background**: Gray 200
- **Fill**: Primary color
- **Animation**: Width transition 250ms

### Star Ratings
- **Size**: 16px per star
- **Color**: Amber (#F59E0B)
- **Display**: ★ symbol or filled stars

---

## Loading States

### Skeleton Screens
```css
background: linear-gradient(
  90deg,
  #F3F4F6 0%,
  #E5E7EB 20%,
  #F3F4F6 40%,
  #F3F4F6 100%
);
background-size: 200% 100%;
animation: shimmer 1.5s infinite;
```

### Spinners
- **Size**: 20px (inline), 40px (full-screen)
- **Color**: Primary blue
- **Animation**: Rotate 1s linear infinite

---

## Platform-Specific Notes

### iOS Specific
- **Navigation bar**: Translucent background
- **Tab bar**: Blurred background
- **Modals**: Slide up from bottom
- **Swipe gestures**: Back gesture from left edge

### Android Specific
- **App bar**: Solid background
- **Bottom nav**: Solid background
- **FAB**: Floating action button (optional)
- **Modals**: Fade in with backdrop

---

## Design Tokens Export (JSON)

```json
{
  "color": {
    "primary": "#3B82F6",
    "success": "#10B981",
    "warning": "#F59E0B",
    "error": "#EF4444",
    "gray": {
      "50": "#F9FAFB",
      "100": "#F3F4F6",
      "900": "#111827"
    }
  },
  "spacing": {
    "xs": "4px",
    "sm": "8px",
    "md": "16px",
    "lg": "24px",
    "xl": "32px"
  },
  "fontSize": {
    "xs": "12px",
    "sm": "14px",
    "base": "16px",
    "lg": "18px",
    "xl": "20px",
    "2xl": "24px"
  },
  "borderRadius": {
    "sm": "4px",
    "md": "8px",
    "lg": "12px",
    "full": "9999px"
  }
}
```

---

## Flutter Implementation Notes

### Widget Mapping
- **Screens**: `Scaffold` with `AppBar` + `Body` + `BottomNavigationBar`
- **Cards**: `Card` widget or `Container` with decoration
- **Buttons**: `ElevatedButton`, `TextButton`, `IconButton`
- **Forms**: `Form` + `TextFormField`
- **Lists**: `ListView.builder` or `GridView`
- **Navigation**: `Navigator 2.0` or `go_router` package

### Theme Configuration
```dart
ThemeData(
  primaryColor: Color(0xFF3B82F6),
  scaffoldBackgroundColor: Colors.white,
  fontFamily: 'SF Pro Text', // iOS
  textTheme: TextTheme(
    bodyLarge: TextStyle(fontSize: 16, fontWeight: FontWeight.w400),
    headlineMedium: TextStyle(fontSize: 24, fontWeight: FontWeight.w600),
  ),
)
```

---

**Next Steps**:
1. Build component library using these tokens
2. Create wireframe screens with consistent spacing
3. Export as Figma or HTML prototypes
4. Handoff to development with token JSON

---

**Version History**:
- 2026-01-06: Initial design system foundation
