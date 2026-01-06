# Berth Management System - Design System

**Version**: 1.0.0
**Last Updated**: 2024-12-28
**Status**: Active

---

## Overview

This design system provides comprehensive guidelines for building consistent, accessible, and professional user interfaces for the Berth Management System. Based on logistics/SaaS industry best practices with WCAG 2.1 AA compliance.

---

## Design Principles

1. **Clarity** - Information hierarchy clear at first glance
2. **Efficiency** - Common tasks in 3 clicks or less
3. **Consistency** - Same patterns across all screens
4. **Responsiveness** - Works on all device sizes
5. **Accessibility** - WCAG 2.1 AA compliant (4.5:1 contrast minimum)

---

## Color Palette

### Primary Colors

| Token         | Light Mode | Dark Mode | Usage                        |
| ------------- | ---------- | --------- | ---------------------------- |
| Primary       | `#2563EB`  | `#60A5FA` | Buttons, links, focus states |
| Primary Light | `#3B82F6`  | `#93C5FD` | Hover states, backgrounds    |
| Primary Dark  | `#1D4ED8`  | `#3B82F6` | Active states                |

### Secondary Colors

| Token           | Light Mode | Dark Mode | Usage                   |
| --------------- | ---------- | --------- | ----------------------- |
| Secondary       | `#475569`  | `#94A3B8` | Neutral emphasis, icons |
| Secondary Light | `#64748B`  | `#CBD5E1` | Borders, dividers       |
| Secondary Dark  | `#334155`  | `#64748B` | Text secondary          |

### Semantic Colors

| Status  | Light Mode | Dark Mode | Usage                |
| ------- | ---------- | --------- | -------------------- |
| Success | `#4CAF50`  | `#4ADE80` | Completed, delivered |
| Warning | `#FF9800`  | `#FBBF24` | In progress, alerts  |
| Error   | `#F44336`  | `#F87171` | No-show, errors      |
| Info    | `#2196F3`  | `#38BDF8` | Confirmed, info      |

### Background & Text

| Token              | Light Mode | Dark Mode |
| ------------------ | ---------- | --------- |
| Background Default | `#F8FAFC`  | `#0F172A` |
| Background Paper   | `#FFFFFF`  | `#1E293B` |
| Text Primary       | `#1E293B`  | `#F8FAFC` |
| Text Secondary     | `#475569`  | `#CBD5E1` |
| Divider            | `#E2E8F0`  | `#334155` |

### Domain-Specific Colors

#### Reservation Status

| Status      | Color  | Hex       |
| ----------- | ------ | --------- |
| Pending     | Yellow | `#FFC107` |
| Confirmed   | Blue   | `#2196F3` |
| Arrived     | Teal   | `#009688` |
| In Progress | Orange | `#FF9800` |
| Completed   | Green  | `#4CAF50` |
| Cancelled   | Gray   | `#9E9E9E` |
| No-Show     | Red    | `#F44336` |

#### Temperature Zones

| Zone    | Color  | Hex       |
| ------- | ------ | --------- |
| Ambient | Green  | `#4CAF50` |
| Chilled | Blue   | `#2196F3` |
| Frozen  | Purple | `#9C27B0` |

#### Berth Status

| Status      | Color  | Hex       |
| ----------- | ------ | --------- |
| Available   | Green  | `#4CAF50` |
| Occupied    | Orange | `#FF9800` |
| Maintenance | Gray   | `#9E9E9E` |
| Reserved    | Blue   | `#2196F3` |

---

## Typography

### Font Stack

```css
/* Primary */
font-family: 'Inter', 'Noto Sans JP', 'Helvetica', 'Arial', sans-serif;

/* Monospace */
font-family: 'JetBrains Mono', 'Fira Code', 'Consolas', monospace;
```

### Type Scale (1.25 ratio)

| Element  | Size | Weight | Line Height | Usage             |
| -------- | ---- | ------ | ----------- | ----------------- |
| H1       | 48px | 700    | 1.25        | Hero, page titles |
| H2       | 36px | 600    | 1.25        | Section headers   |
| H3       | 30px | 600    | 1.375       | Card titles       |
| H4       | 24px | 500    | 1.375       | Subsection        |
| H5       | 20px | 500    | 1.5         | Widget headers    |
| H6       | 18px | 500    | 1.5         | Small headers     |
| Body 1   | 16px | 400    | 1.625       | Main content      |
| Body 2   | 14px | 400    | 1.625       | Secondary content |
| Caption  | 12px | 400    | 1.5         | Labels, hints     |
| Overline | 12px | 600    | 1.5         | Categories        |

### Font Weights

| Weight   | Value | Usage          |
| -------- | ----- | -------------- |
| Light    | 300   | Large displays |
| Regular  | 400   | Body text      |
| Medium   | 500   | Buttons, links |
| Semibold | 600   | Headings       |
| Bold     | 700   | Emphasis       |

---

## Spacing System

Based on 4px grid unit.

| Token | Value | Usage                    |
| ----- | ----- | ------------------------ |
| xs    | 4px   | Tight spacing, icon gaps |
| sm    | 8px   | Related elements         |
| md    | 16px  | Component padding        |
| lg    | 24px  | Section spacing          |
| xl    | 32px  | Major sections           |
| 2xl   | 48px  | Large gaps               |
| 3xl   | 64px  | Hero spacing             |

---

## Border Radius

| Token | Value  | Usage                   |
| ----- | ------ | ----------------------- |
| sm    | 4px    | Subtle rounding         |
| md    | 8px    | Default (cards, inputs) |
| lg    | 12px   | Larger components       |
| xl    | 16px   | Modals, panels          |
| full  | 9999px | Pills, avatars          |

---

## Shadows

### Light Mode

| Level | Value                          | Usage            |
| ----- | ------------------------------ | ---------------- |
| sm    | `0 1px 2px rgba(0,0,0,0.05)`   | Subtle elevation |
| md    | `0 2px 4px rgba(0,0,0,0.08)`   | Cards (default)  |
| lg    | `0 4px 8px rgba(0,0,0,0.1)`    | Hover states     |
| xl    | `0 8px 16px rgba(0,0,0,0.12)`  | Dropdowns        |
| 2xl   | `0 16px 32px rgba(0,0,0,0.15)` | Modals           |

### Dark Mode

Use lighter borders instead of shadows for elevation hierarchy.

---

## Layout

### Breakpoints

| Name | Width  | Layout                   |
| ---- | ------ | ------------------------ |
| xs   | 0      | Mobile - single column   |
| sm   | 600px  | Tablet - compact sidebar |
| md   | 900px  | Small desktop            |
| lg   | 1200px | Desktop - full sidebar   |
| xl   | 1536px | Large desktop            |

### Dimensions

| Element           | Value  |
| ----------------- | ------ |
| Sidebar Width     | 240px  |
| Sidebar Collapsed | 72px   |
| Header Height     | 64px   |
| Mobile Header     | 56px   |
| Max Content Width | 1440px |
| Min Touch Target  | 44px   |

---

## Component Guidelines

### Buttons

**Variants**:

- **Contained**: Primary actions (save, submit)
- **Outlined**: Secondary actions (cancel, back)
- **Text**: Tertiary actions (learn more, links)

**States**:

- Default, Hover (+shadow), Active (-1 brightness), Disabled (40% opacity), Loading

**Rules**:

- No text transform (textTransform: none)
- Min height: 44px (touch target)
- Border radius: 8px
- Padding: 8px 16px

### Cards

**Rules**:

- Border radius: 12px
- Shadow: 0 2px 4px rgba(0,0,0,0.08)
- Padding: 16px
- Hover: Elevated shadow

### Form Inputs

**Rules**:

- Label above input
- Border radius: 8px
- Required fields marked with \*
- Error messages below input
- Focused: 2px primary border

### Tables

**Rules**:

- Striped rows (alternating background)
- Sticky header
- Sortable columns
- Pagination: 20, 50, 100 rows
- Header: uppercase, 12px, 600 weight

### Dialogs/Modals

**Rules**:

- Border radius: 16px
- Title: 20px, 600 weight
- Padding: 24px
- Max width: 600px (default)
- Backdrop: rgba(0,0,0,0.5)

### Navigation

**Sidebar**:

- Width: 240px (desktop), 72px (collapsed)
- Active item: primary color background (8% opacity)
- Hover: subtle background change

**Header**:

- Height: 64px
- Sticky on scroll
- Border bottom: 1px

---

## Interaction Patterns

### Loading States

- Skeleton loaders for content areas
- Spinner for buttons (inside button)
- Progress bar for multi-step processes

### Error States

- Red border on invalid inputs
- Error message below input
- Alert banners for page-level errors
- Use aria-live for screen readers

### Empty States

- Centered illustration
- Descriptive message
- Action button when applicable

### Hover/Focus States

- Visible focus outline (2px)
- Color transition: 200ms
- Scale avoided (causes layout shift)

### Transitions

| Type    | Duration |
| ------- | -------- |
| Fastest | 150ms    |
| Fast    | 200ms    |
| Normal  | 300ms    |
| Slow    | 375ms    |

**Easing**: cubic-bezier(0.4, 0, 0.2, 1)

---

## Accessibility Checklist

- [ ] Color contrast minimum 4.5:1 for text
- [ ] Touch targets minimum 44x44px
- [ ] Focus indicators visible
- [ ] Alt text for images
- [ ] ARIA labels for interactive elements
- [ ] Keyboard navigation support
- [ ] Screen reader friendly
- [ ] Reduced motion option

---

## File Structure

```
apps/web/src/lib/
├── theme.ts              # Main theme export
└── theme/
    ├── index.ts          # Barrel export
    ├── palette.ts        # Color definitions
    ├── typography.ts     # Typography config
    ├── spacing.ts        # Spacing, shadows, layout
    └── components.ts     # MUI component overrides
```

---

## Usage

```typescript
import { theme, darkTheme } from '@/lib/theme';
import { reservationStatusColors, temperatureZoneColors } from '@/lib/theme';

// Access custom colors
const arrivedColor = theme.custom.reservationStatus.arrived;
const frozenColor = theme.custom.temperatureZone.frozen;
```

---

## Related Documents

- [UI Requirements (PRD)](../prd-v2/technical/07-ui-requirements.md)
- [Code Standards](../code-standards.md)
- [User Personas](../prd-v2/business/04-user-personas.md)
