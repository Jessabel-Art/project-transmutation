# Project Transmutation — Typography

> Brand: Alchemize Business Services LLC
> Public Name: Alchemize Business Services
> Internal Platform: Project Transmutation
> Version: 1.0

---

# Purpose

This document defines the complete typography system for Project Transmutation.

Typography establishes hierarchy, readability, consistency, and professionalism across every digital experience, including:

- Public website
- Client Portal
- CRM
- Administrative dashboards
- Internal tools
- Documentation
- Marketing assets

This document serves as the single source of truth for all typography decisions.

No component should introduce new font families, font scales, or text styles without updating this document.

---

# Typography Philosophy

Typography exists to communicate information—not decoration.

Every typographic decision should improve:

- Readability
- Accessibility
- Scannability
- Information hierarchy
- Visual consistency

Good typography should become almost invisible to the user.

Users should notice the content before they notice the fonts.

---

# Design Principles

The typography system follows five principles.

## 1. Readability First

Text should remain comfortable to read across:

- Desktop
- Tablet
- Mobile
- Large monitors

No typography decision should reduce readability for stylistic purposes.

---

## 2. Consistent Hierarchy

Users should immediately recognize:

- page titles
- section titles
- subsection titles
- body copy
- captions
- helper text

Hierarchy should be established through:

- size
- weight
- spacing

—not color alone.

---

## 3. Minimal Font Families

The interface should use as few font families as possible.

Limiting typography improves:

- performance
- consistency
- maintainability
- loading speed

---

## 4. Accessibility

Typography should meet WCAG accessibility guidance.

Avoid:

- overly thin fonts
- extremely small text
- excessive line length
- poor contrast

---

## 5. Professional Appearance

Typography should reinforce the Alchemize brand.

It should feel:

- modern
- trustworthy
- organized
- premium
- calm

---

# Font Families

## Primary Typeface

### Manrope

Purpose

- Hero headings
- Page headings
- Section titles
- Navigation
- Primary marketing content

Characteristics

- Modern
- Geometric
- Highly legible
- Professional
- Clean

---

## Secondary Typeface

### Inter

Purpose

- Paragraphs
- Forms
- Dashboards
- Tables
- Documentation
- Buttons
- Labels
- Interface components

Characteristics

- Neutral
- Excellent screen readability
- Optimized for digital interfaces
- Extensive language support

---

# Font Loading Strategy

Fonts should be loaded locally whenever practical.

Preferred implementation:

- next/font
- variable fonts
- preload critical fonts

Avoid loading unnecessary font weights.

---

# Font Weights

## 400

Regular body text

---

## 500

Buttons

Labels

Navigation

---

## 600

Section headings

Cards

Component titles

---

## 700

Primary headings

Hero content

Important emphasis

---

## 800

Reserved for:

- Landing page hero
- Marketing campaigns

Avoid using 800 throughout the interface.

---

# Type Scale

## Display

Purpose

Landing page hero

Size

64px

Weight

700

Line Height

1.1

---

## H1

48px

700

1.2

---

## H2

36px

700

1.25

---

## H3

30px

600

1.3

---

## H4

24px

600

1.35

---

## H5

20px

600

1.4

---

## H6

18px

600

1.45

---

## Body Large

18px

400

1.75

---

## Body

16px

400

1.7

---

## Small

14px

400

1.6

---

## Caption

12px

400

1.5

Captions should never be used for essential information.

---

# Responsive Scaling

Typography should scale naturally across devices.

Recommended behavior:

Desktop

Display sizes remain unchanged.

Tablet

Reduce Display and H1 by one level.

Mobile

Reduce:

Display

H1

H2

while maintaining hierarchy.

Body text should remain at least 16px.

Avoid shrinking body copy below 16px on mobile.

---

# Line Length

Ideal reading width:

60–75 characters

Maximum:

85 characters

Large paragraphs should never span the full width of large monitors.

Containers should limit reading width automatically.

---

# Line Height

Headings

1.2–1.4

Paragraphs

1.6–1.8

Tables

1.5

Forms

1.5

Navigation

1.4

---

# Letter Spacing

Display

-0.03em

Headings

-0.02em

Body

Normal

Captions

0.01em

Buttons

0.01em

Letter spacing should be subtle.

---

# Paragraph Spacing

Paragraphs should be separated by spacing rather than indentation.

Recommended spacing:

1rem–1.5rem

Large content blocks may use larger spacing for readability.

---

# Text Alignment

Default alignment:

Left

Avoid centered paragraphs except:

- Hero sections
- Marketing callouts
- Testimonials

Right alignment should be reserved for numeric values.

Justified text should not be used.

---

# Text Emphasis

Preferred order:

1. Weight
2. Position
3. Whitespace

Avoid relying on:

- ALL CAPS
- excessive bold
- excessive italics
- multiple emphasis styles simultaneously

---

# Links

Links should remain recognizable.

Use:

- semantic color
- hover state
- focus state

Avoid removing all visual distinction from hyperlinks.

---

# Lists

Lists should improve readability.

Bullets should remain aligned.

Nested lists should maintain consistent spacing.

Avoid long uninterrupted bullet lists.

---

# Forms

Labels

16px

500

Helper text

14px

400

Validation messages

14px

500

Input text

16px

400

Placeholder text should always appear visually distinct from entered content.

---

# Tables

Tables should prioritize readability over density.

Recommended:

Header

14–16px

600

Body

14–16px

400

Numeric columns should use tabular figures whenever available.

---

# Accessibility Requirements

Typography must meet WCAG recommendations.

Requirements:

- Minimum 16px body text
- Adequate line spacing
- Sufficient contrast
- Zoom support to 200%
- No information conveyed solely by typography

Users should be able to comfortably read content without adjusting browser settings.

---

# Typography in Components

Buttons

Medium weight

Short labels

Cards

Heading + supporting text

Forms

Label

Input

Helper text

Validation message

Tables

Header

Rows

Actions

Navigation

Consistent sizing

Consistent spacing

No arbitrary font changes

---

# Typography Consistency Rules

Do not introduce:

- decorative fonts
- script fonts
- condensed fonts
- novelty fonts

Avoid:

- multiple heading styles for identical hierarchy
- inconsistent spacing
- arbitrary font weights
- mixed capitalization styles

Typography should remain predictable throughout the platform.

---

# Future Expansion

As Project Transmutation grows into a multi-application platform, all future products—including the Client Portal, CRM, and administrative dashboards—must inherit this typography system.

Adjustments may be introduced for specialized interfaces, but they should extend this document rather than replace it.

Consistency across applications reinforces trust, usability, and brand recognition.