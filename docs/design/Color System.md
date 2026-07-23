# Project Transmutation — Color System

> Brand: Alchemize Business Services LLC  
> Public Name: Alchemize Business Services  
> Internal Platform: Project Transmutation  
> Version: 1.0

---

# Purpose

This document defines the complete color system for Project Transmutation.

It serves as the single source of truth for every color used throughout the website, client portal, internal dashboards, documentation, and future applications.

This document defines:

- Brand colors
- Semantic colors
- Surface hierarchy
- Background colors
- Border colors
- Interactive states
- Accessibility requirements
- CSS variable conventions
- Tailwind mappings
- Component usage standards

No component should introduce new colors unless this document is updated first.

---

# Design Philosophy

Color should communicate meaning before aesthetics.

Every color must have a defined purpose.

The interface should prioritize:

- clarity
- professionalism
- accessibility
- consistency
- readability
- trust

Decorative color usage should always remain secondary to usability.

---

# Brand Palette

## Primary

### Emerald

Represents:

- Growth
- Transformation
- Organization
- Progress

Primary Brand Color

| Property | Value |
|----------|-------|
| Hex | `#0F766E` |
| RGB | `15, 118, 110` |
| HSL | `176°, 77%, 26%` |

---

## Secondary

### Deep Navy

Represents:

- Trust
- Stability
- Intelligence
- Professionalism

| Property | Value |
|----------|-------|
| Hex | `#1E3A5F` |
| RGB | `30, 58, 95` |
| HSL | `213°, 52%, 25%` |

---

## Accent

### Gold

Represents:

- Achievement
- Value
- Excellence
- Success

Gold should be used sparingly.

Recommended uses:

- Icons
- Awards
- Highlights
- Premium callouts
- Small accents

Not recommended for:

- Large backgrounds
- Paragraph text
- Primary buttons

| Property | Value |
|----------|-------|
| Hex | `#C89B3C` |
| RGB | `200, 155, 60` |
| HSL | `44°, 56%, 51%` |

---

# Neutral Palette

## White

```
#FFFFFF
```

Purpose

- Primary page background

---

## Off White

```
#F8FAFC
```

Purpose

- Alternate sections
- Cards
- Subtle contrast

---

## Gray 100

```
#F1F5F9
```

Purpose

- Inputs
- Disabled backgrounds

---

## Gray 200

```
#E2E8F0
```

Purpose

- Borders
- Dividers

---

## Gray 400

```
#94A3B8
```

Purpose

- Placeholder text
- Disabled icons

---

## Gray 600

```
#475569
```

Purpose

- Secondary text

---

## Gray 900

```
#0F172A
```

Purpose

- Primary text

---

# Semantic Colors

These colors communicate meaning.

They should never be reassigned for decorative purposes.

---

## Success

Purpose

- Successful actions
- Completed workflows
- Confirmations

| Property | Value |
|----------|-------|
| Hex | `#16A34A` |

---

## Warning

Purpose

- Caution
- Pending review
- Missing information

| Property | Value |
|----------|-------|
| Hex | `#D97706` |

---

## Error

Purpose

- Validation errors
- Failures
- Dangerous actions

| Property | Value |
|----------|-------|
| Hex | `#DC2626` |

---

## Information

Purpose

- Informational messages
- Tips
- Neutral notifications

| Property | Value |
|----------|-------|
| Hex | `#2563EB` |

---

# Surface Hierarchy

Color establishes visual hierarchy.

## Surface 0

```
#FFFFFF
```

Primary application background.

---

## Surface 1

```
#F8FAFC
```

Secondary sections.

---

## Surface 2

```
#F1F5F9
```

Cards.

---

## Surface 3

```
#E2E8F0
```

Nested cards.

---

## Surface 4

```
#CBD5E1
```

Disabled surfaces.

---

# Text Hierarchy

## Primary

```
#0F172A
```

Body copy.

---

## Secondary

```
#475569
```

Supporting content.

---

## Muted

```
#64748B
```

Descriptions.

---

## Disabled

```
#94A3B8
```

Inactive elements.

---

## Inverse

```
#FFFFFF
```

Dark backgrounds.

---

# Border Colors

## Primary Border

```
#E2E8F0
```

---

## Strong Border

```
#CBD5E1
```

---

## Focus Border

```
#0F766E
```

---

## Error Border

```
#DC2626
```

---

# Interactive States

## Primary Button

Background

```
#0F766E
```

Hover

```
#115E59
```

Active

```
#134E4A
```

Disabled

```
#94A3B8
```

---

## Secondary Button

Background

```
#1E3A5F
```

Hover

```
#1E40AF
```

Active

```
#1D4ED8
```

---

## Links

Default

```
#0F766E
```

Hover

```
#115E59
```

Visited

```
#1E3A5F
```

---

# Form States

## Default

Border

```
#CBD5E1
```

---

## Hover

Border

```
#94A3B8
```

---

## Focus

Border

```
#0F766E
```

Ring

```
rgba(15,118,110,.25)
```

---

## Error

Border

```
#DC2626
```

Background

```
#FEF2F2
```

---

## Success

Border

```
#16A34A
```

Background

```
#F0FDF4
```

---

# Accessibility Requirements

Every color combination must meet WCAG AA standards.

Minimum contrast ratios:

| Content | Ratio |
|----------|-------|
| Normal Text | 4.5:1 |
| Large Text | 3:1 |
| UI Components | 3:1 |
| Focus Indicators | 3:1 |

Color must never be the only method used to communicate meaning.

Required alternatives include:

- icons
- labels
- helper text
- patterns
- status messages

---

# Dark Theme Strategy

Dark mode is not part of the initial release.

However, every new component should avoid assumptions that prevent future dark mode implementation.

Recommended future mapping:

| Light | Dark |
|---------|------|
| White | Slate 950 |
| Off White | Slate 900 |
| Gray 900 | Slate 100 |
| Gray 600 | Slate 300 |

The semantic meaning of colors must remain consistent between themes.

---

# CSS Variable Naming

Use semantic variable names instead of hardcoded colors.

Example:

```css
--color-primary
--color-primary-hover
--color-secondary
--color-accent

--color-success
--color-warning
--color-error
--color-info

--color-text-primary
--color-text-secondary

--color-border
--color-border-focus

--color-surface
--color-surface-secondary
```

Avoid variables such as:

```css
--green
--blue
--gray1
--gray2
```

Variables should describe purpose rather than appearance.

---

# Tailwind Mapping

The project should expose colors through semantic Tailwind tokens.

Example naming:

```text
primary
secondary
accent

success
warning
error
info

surface
background

text-primary
text-secondary

border
border-focus
```

Components should reference semantic tokens rather than raw hexadecimal values.

---

# Component Usage Guidelines

## Primary

Use Emerald for:

- Primary buttons
- Active navigation
- Primary calls to action
- Links
- Focus indicators

---

## Secondary

Use Navy for:

- Headers
- Navigation
- Dashboard sections
- Professional emphasis

---

## Accent

Use Gold only for:

- Achievement indicators
- Premium highlights
- Small decorative accents
- Status emphasis

Avoid using Gold as a dominant interface color.

---

## Semantic Colors

Never use:

- Red for decoration
- Green for branding
- Yellow for layout accents

Semantic colors must retain their intended meaning throughout the application.

---

# Future Expansion

As Project Transmutation grows, additional color tokens may be introduced for:

- Client Portal
- CRM
- Analytics
- Government Contracting
- Administrative Dashboard
- Mobile Application

New colors should extend this system rather than replace it.

Consistency is preferred over novelty.

Every new color must have a documented purpose before being introduced into production.