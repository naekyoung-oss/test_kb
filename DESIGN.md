# Salt Design System - Comprehensive Design Guide

## Table of Contents
1. [Overview](#overview)
2. [Project Description & Purpose](#project-description--purpose)
3. [Design Principles & Philosophy](#design-principles--philosophy)
4. [Component Architecture & Structure](#component-architecture--structure)
5. [Design Patterns](#design-patterns)
6. [Visual & UX Design System Details](#visual--ux-design-system-details)
7. [Design Tooling & Processes](#design-tooling--processes)
8. [Design Decisions & Foundations](#design-decisions--foundations)
9. [Accessibility Standards](#accessibility-standards)
10. [Theming System](#theming-system)

---

## Overview

**Salt** is J.P. Morgan's open-source design system, providing accessible components and extensive design resources to create exceptional digital experiences across financial services and other industries.

### Key Stats
- **Repository**: [https://github.com/jpmorganchase/salt-ds](https://github.com/jpmorganchase/salt-ds)
- **Website**: [https://www.saltdesignsystem.com](https://www.saltdesignsystem.com)
- **Language**: TypeScript (80.3%), React-based
- **License**: Apache 2.0
- **Contributors**: 66+ team members
- **Status**: Actively maintained and developed

---

## Project Description & Purpose

### What is Salt DS?

Salt is a comprehensive, production-ready design system built on React that enables teams to build high-quality, accessible digital products with consistency and efficiency. It's designed with a focus on:

- **Accessibility**: WCAG 2.1 compliant (AA standards)
- **Customization**: Flexible theming and styling support
- **Ease-of-use**: Intuitive component APIs and comprehensive documentation

### Core Purpose

Salt addresses the need for:
1. A unified design language across J.P. Morgan's lines of business
2. High-quality, accessible components ready for production use
3. Flexible theming to support brand consistency and user preferences
4. Lightweight, performant solutions with minimal dependencies
5. Pattern-driven solutions for complex UI requirements

### Target Users

- J.P. Morgan internal teams across CIB (Corporate & Investment Banking)
- External financial services organizations
- Organizations seeking accessible, customizable component systems
- Teams migrating from legacy design systems (UITK)

---

## Design Principles & Philosophy

### Five Core Design Goals

Salt was developed with the following foundational design goals:

1. **Providing a comprehensive set of commonly-used UI controls**
   - Components address frequent use cases across business domains
   - Focus on quality over quantity
   - Components are small, reusable building blocks

2. **Complying with WCAG 2.1 accessibility guidelines**
   - Accessibility is a core requirement, not an afterthought
   - Support for screen readers and assistive technologies
   - Digital inclusion is a commitment, not an option
   - Components support diverse user needs

3. **Lightweight and performant**
   - Minimal third-party dependencies
   - Built from the ground up with performance in mind
   - Easy to keep up-to-date
   - Components don't bloat applications

4. **Flexible styling and theming support**
   - Token-driven styling through CSS variables
   - Support for multiple themes (JPM Brand, Legacy/UITK)
   - Light and dark mode variants
   - Multiple density support

5. **Minimizing dependencies on third-party libraries**
   - Most components built in-house
   - Strategic integration of best-in-class solutions only
   - Examples: AG Grid for data grids, Highcharts for charts
   - Treated as peer dependencies to avoid version lock-in

### Design Philosophy

Salt follows a **pattern-driven system** approach:

> "We can't build components for every use case across every line of business, so we focus on building small, quality components and demonstrate putting them together as pattern examples for specific business requirements."

This philosophy manifests as:

- **Small Components**: Self-contained, focused functionality
- **Flexible Patterns**: Pre-built compositions showing how to combine components
- **Business-Oriented Solutions**: Patterns tailored to specific business needs
- **Composable APIs**: Components designed to work together seamlessly

### Key Philosophical Tenets

1. **Consistency through Design Tokens**
   - Styling driven holistically through CSS variables
   - Single source of truth for visual properties
   - Easy updates across entire system

2. **Systematic Spacing Grid**
   - 4px scaling grid basis
   - Supports four density systems
   - Components "fit" together cohesively

3. **Composable by Design**
   - Addressed friction points of legacy APIs
   - Features for common use cases
   - Designed for composition with other elements
   - Nuanced cases supported through composition

4. **Lightweight and Dependency-Light**
   - Vanilla CSS, no heavy frameworks
   - Minimal external dependencies
   - Easy to customize and maintain

---

## Component Architecture & Structure

### Package Organization

Salt is organized as a monorepo with specialized packages:

```
packages/
├── core/                 # Stable components (production-ready)
├── lab/                  # Experimental components (RC - under development)
├── theme/                # Design tokens and CSS styling
├── icons/                # SVG-based icon components
├── styles/               # Style injection implementation
├── countries/            # Country symbol components (ISO 3166)
├── data-grid/            # Experimental data grid implementation
├── ag-grid-theme/        # Custom AG Grid theming
└── window/               # Desktop support (OpenFin, etc.)
```

### Component Lifecycle

Components follow a maturation path:

1. **Release Candidate (RC)** - `@salt-ds/lab`
   - Under active development
   - May contain bugs or incomplete features
   - Subject to breaking changes
   - Requires caution; feedback-driven development
   - Available in `@salt-ds/lab` package

2. **Alpha** - `@salt-ds/core`
   - Thoroughly tested and reviewed
   - Known level of accessibility achieved
   - Aligns with Salt brand guidelines
   - Adheres to business requirements
   - Production-ready
   - Follows semantic versioning
   - Well-documented and supported

### Component Characteristics

All components share common characteristics:

**Base Properties**
- Accessibility attributes (ARIA labels, roles)
- Event handlers (onClick, onChange, etc.)
- Styling props for customization
- State management (disabled, read-only, loading, etc.)

**State Support**
- **Enabled**: Normal interactive state
- **Disabled**: Completely non-interactive
- **Read-only**: Viewable and interactive without modification
- **Validation states**: Error, warning, success, info

**Composition Support**
- Props for common customization
- Designed to work with other components
- Supports composition for nuanced cases
- Consistent API patterns across similar components

### Component Categories

Salt provides components across multiple categories:

1. **Form Controls**
   - Button, Input, Checkbox, Radio Button
   - Dropdown, ComboBox, TextField
   - FormField (wrapper component)

2. **Data Display**
   - Table, DataGrid
   - Avatar, Badge, Card, Chip
   - StatusIndicator

3. **Navigation**
   - Navigation, VerticalNavigation
   - Breadcrumb, Tabs
   - AppHeader

4. **Feedback & Status**
   - Dialog, Toast/Notification
   - Tooltip, Popover
   - ProgressBar, Spinner

5. **Layouts**
   - Stack (Flex-based layouts)
   - Grid (CSS Grid-based layouts)
   - SaltProvider (Theme provider)

6. **Content**
   - Text typographic components
   - Icon components
   - Divider, Separator

---

## Design Patterns

### Pattern-Driven Approach

Salt recognizes that components alone aren't sufficient for complex UI requirements. The system provides **pattern examples** that demonstrate how to compose components for specific business scenarios.

### Available Patterns

**Data & Content**
- Analytical Dashboard
- Content Status
- Data Grid (complex table patterns)

**Forms**
- Standard Forms (layouts and best practices)
- Forms with Progressive Disclosure
- Contact Details
- International Address Form
- International Phone Number Input
- File Upload

**Navigation & Structure**
- App Header
- Navigation
- Vertical Navigation
- Breadcrumbs
- Keyboard Shortcuts

**Information Display**
- Header Block
- Metric
- Indication
- Button Bar

**Dialogs & Overlays**
- Announcement Dialog
- Preferences Dialog
- Search

**Complex Interactions**
- Menu Button
- Split Button
- Selectable Card
- List Builder
- List Filtering
- Wizard

### Pattern Structure

Each pattern includes:

1. **When to Use**: Context and use cases
2. **How to Build**: Anatomy and composition guidance
3. **Layout Variations**: Different display configurations
4. **Best Practices**: Design recommendations
5. **Code Examples**: Implementation guidance
6. **Visual Examples**: Design mockups

### Forms Pattern - Example

The **Forms pattern** demonstrates:

- **Anatomy**: Headings, labels, controls, helper text, button bars
- **Layouts**:
  - Standard layout (column-based)
  - Multiple columns (for experienced users or space constraints)
  - Full page (for long/complex forms)
  - Overlay/Dialog (for smaller forms)
- **Field & Background Combinations**: Visual hierarchy strategies
- **Label Placement**: Top or left placement options
- **Progressive Disclosure**: Expandable sections, opt-in sections
- **Compact Forms**: Dense data entry or read-only summaries
- **Label Strategy**: Short labels vs. comprehensive questions

---

## Visual & UX Design System Details

### Design Tokens

Salt uses a **three-tier token structure** for maximum flexibility:

#### 1. Foundation Tokens
**Base-level tokens** representing raw design values at the core of the system.

Examples:
- Colors: `--salt-color-red-500`, `--salt-color-teal-200`
- Spacing: `--salt-spacing-100`, `--salt-spacing-200`
- Typography: Base font sizes, weights
- Elevation: Shadow values
- Duration: Animation timing values

#### 2. Palette Tokens
**Collections of foundation tokens** referenced by semantic tokens.

Purpose:
- Enable mode switching (light/dark)
- Allow single semantic token to have multiple values
- Never referenced directly in components

#### 3. Characteristic (Semantic) Tokens
**Semantic, intent-driven tokens** that define design elements by meaning.

Naming Pattern: `--salt-{characteristic}-{context}-{property}`
- Examples: `--salt-actionable-cta-background`, `--salt-text-secondary-foreground`
- Always referenced in components and patterns
- Reference palette tokens or foundations
- Define styling by semantic purpose, not literal appearance

### Color System

#### Color Palette

Salt provides a comprehensive color system with:

**Core Colors**
- Black: `rgb(0, 0, 0)`
- White: `rgb(255, 255, 255)`

**Color Families** (each with tints 100-900)
- **Brown**: Warm tones (brown-100 to brown-900)
- **Teal**: Primary accent color range
- **Gray**: Neutral grays for text and backgrounds
- **Red**: Error/danger states
- **Orange**: Warning states
- **Green**: Success states
- **Blue**: Information states
- **Purple**: Secondary accent colors

Each color family includes 9 tints, enabling:
- Light tints (100-300): Backgrounds, light fills
- Mid-range (400-600): Interactive elements
- Dark tints (700-900): Text, borders, deep fills

#### Theme Colors

**JPM Brand Theme** (recommended)
- Aligned with J.P. Morgan corporate branding
- Developed with Corporate Brand and CIB Marketing
- Modern, professional appearance
- Uses Amplitude font for headings

**Legacy (UITK) Theme** (migration support)
- Maintains compatibility with predecessor system
- For gradual migration from older design system
- Eventually to be phased out in favor of Brand theme

#### Mode Support

**Light Mode**
- Three background options:
  - Snow (primary): Main backgrounds
  - Marble (secondary): Secondary regions
  - Limestone (tertiary): Tertiary content areas
- Open, familiar, friendly appearance
- May cause eyestrain with extended use

**Dark Mode**
- Three background options:
  - Jet (primary): Main backgrounds
  - Granite (secondary): Secondary regions
  - Leather (tertiary): Tertiary content areas
- Reduced eye strain in low-light conditions
- Equivalent mapped colors to light mode
- Better for continuous use

**Mixed Modes**
- Regions can mix light and dark modes
- Implementation at region level (not component level)
- Used strategically to emphasize certain content areas

### Spacing System

#### Spacing Grid

Salt's spacing system uses a **4px base unit** that scales with density:

**Spacing Tokens**: `--salt-spacing-25` through `--salt-spacing-950`

```
Base unit: --salt-spacing-100 = 4px (varies with density)

High Density:  4px   (1 unit)
Medium:        8px   (2 units)
Low:          12px   (3 units)
Mobile:       16px   (4 units)
```

**Desktop Density Scaling**
| Token | High | Medium | Low | Mobile |
|-------|------|--------|-----|--------|
| --salt-spacing-25 | 1px | 2px | 3px | 4px |
| --salt-spacing-100 | 4px | 8px | 12px | 16px |
| --salt-spacing-300 | 12px | 24px | 36px | 24px |
| --salt-spacing-600 | 24px | 48px | 72px | 36px |

#### Fixed Spacing

Fixed spacing tokens (`--salt-spacing-fixed-100` to `--salt-spacing-fixed-1200`) remain constant across all densities (1px to 12px). Used for:
- Precise element separation requiring uniformity
- Components adjacent to variable-spaced elements

#### Spacing Guidelines

**Hierarchical Spacing**
- Use varied spacing to establish visual hierarchy
- Different spacing levels for headings, content blocks, form elements

**Container Padding**
- Large containers: `--salt-spacing-300`
- Medium containers: `--salt-spacing-200`
- Small containers: `--salt-spacing-100`

**Component Spacing**
- Between buttons: `--salt-spacing-100`
- Between components: `--salt-spacing-300` or `--salt-layout-gap`
- Form field spacing: `--salt-spacing-300` (aligns with responsive grid)

### Density System

#### Desktop Densities

Density determines component size, spacing, and content capacity:

**High Density**
- Ideal for: Data-heavy applications, trading platforms, complex interfaces
- Use when: Screen real estate is critical, expert users
- Scaling: Smallest components and spacing
- Content capacity: Maximum information display

**Medium Density**
- Ideal for: Standard applications and websites
- Use when: Balanced approach between data and usability
- Scaling: Medium component and spacing sizes
- Content capacity: Balanced information display

**Low Density**
- Ideal for: Content-focused, data-light interfaces
- Use when: Readability and whitespace are priorities
- Scaling: Largest components and spacing
- Content capacity: Limited, spacious layouts

#### Mobile Density

- Optimized for phones and tablets
- Ensures touch targets meet accessibility guidelines
- Maintains clear, usable layouts on small screens
- Adjusted spacing and component sizing for touchscreen use

#### Density Implementation

All spacing and typographic elements adjust proportionally when density changes. Components remain visually cohesive regardless of density selection.

**Key Principle**: Select density early in design process and maintain consistency to avoid alignment issues.

### Typography System

#### Font Families

**JPM Brand Theme**
- **Amplitude**: Headings, display styles, action items
- **Open Sans**: Body, labels, notation text
- **PT Mono**: Code blocks and monospace text

**Legacy (UITK) Theme**
- **Open Sans**: All typographic styles
- **PT Mono**: Code blocks

#### Typographic Hierarchy

Seven hierarchy levels with variants:

| Level | Styles | Purpose |
|-------|--------|---------|
| Display | Display1-4 | Key metrics, prominent messaging, mastheads |
| Heading | H1-4 | Content division, clear hierarchy, HTML compliance |
| Body | Body | Default for most components and text |
| Action | Action | Actionable items (buttons, links) |
| Label | Label | Form labels, data grid headings |
| Notation | Notation | Small text, footnotes, disclaimers |
| Code | Code | Code examples and monospace text |

#### Font Weight Variants

Each style offers three weights:
- **Small**: De-emphasize text (lighter weight)
- **Default**: Standard weight
- **Strong**: Emphasize text (heavier weight)

#### Font Sizing

Font sizes vary by:
- **Text style**: Different base sizes per hierarchy level
- **Density**: Adjusts proportionally with selected density
- **Theme**: May vary between JPM Brand and Legacy themes

#### Line Height

- Consistent across all styles: **1.3x font size**
- Ensures readable, aesthetically pleasing text blocks
- Scales with font size and density

#### Text Case Guidelines

**Sentence Case**
- Used for: Body copy, page titles, form labels, chart titles
- Standard readable formatting

**Title Case**
- Used for: Proper nouns, job titles, specific references
- Applied sparingly for specific contexts

**All Capitals**
- Used for: Button labels (prominence and differentiation)
- Generally avoided for regular text

**Italics**
- Applied sparingly to short text segments
- Not used for full sentences or blocks
- Differentiate specific text from surrounding content

### Foundations

#### Additional Foundations Include:

**Elevation & Shadow**
- Shadow and z-index organization
- Creates depth and layer distinction
- Guides visual hierarchy

**Border & Corner Radius**
- Standardized border styles
- Corner radius tokens for consistent rounding

**Duration & Animation**
- Time between user action and system feedback
- Animation timing consistency

**Cursor States**
- Customized cursor appearance for interactions
- Communicates component interactivity

**Elevation**
- Uses shadow and z-index to organize layers
- Adds depth and realism through shadows
- Controls stacking order

**Responsiveness**
- Responsive layouts for different screen sizes
- Density-based breakpoints
- Mobile-first approach when needed

**Data Visualization**
- Color schemes for charts and graphs
- Ensures accessible data presentations

---

## Design Tooling & Processes

### Development Tools & Stack

**Frontend Framework**
- React (16.8+)
- TypeScript for type safety
- Component-based architecture

**Build Tooling**
- Vite for fast builds
- Yarn for package management
- Turbo for monorepo optimization

**Code Quality**
- Biome for linting/formatting (replacing ESLint)
- Storybook for component development and documentation
- Cypress for component testing

**Visual Testing & QA**
- Chromatic for visual regression testing
- QA stories for component variant coverage
- Turbosnap for efficient snapshot testing

### Design Tools

**Figma**
- Salt DS components library in Figma Community
- Variable modes for theme switching (Legacy/Brand)
- Dev Mode for design-to-code handoff
- Separate internal files for accessibility/design specs
- Light and dark mode designs for all four densities
- Template components for composition
- Pattern stickersheets for reference

### Development Workflow

#### Repository Setup
```bash
yarn              # Install dependencies
yarn build        # Build all packages
yarn storybook    # Run development environment
cd site && yarn serve  # Run documentation site
```

#### Testing & Quality
- **Behavioral Testing**: Cypress component tests
- **Visual Testing**: Chromatic (visual regression)
- **QA Stories**: Minimal snapshots for cost efficiency
- **Pull Request Process**: Chromatic label for visual tests

#### Contribution Guidelines

**Pull Request Process**
1. Most PRs should have related GitHub issues
2. Small, focused PRs preferred
3. Include tests (behavioral or visual)
4. Self-review before submission
5. Mark as draft if not ready
6. Write in present tense

**Changeset Documentation**
- Each user-facing change documented in changeset
- Written in past tense
- Format: `Added/Fixed/Changed: description`

#### Component Development Patterns

**Prop Deprecation Process**
1. Add `@deprecated` JSDoc comment with migration path
2. Update component documentation
3. Add changeset with deprecation details

**Theming Changes**
- All changes come from designers
- Tokens must align 100% with Figma
- Proper deprecation process for removed tokens
- Clear communication of breaking changes

### Documentation & Communication

**GitHub Integration**
- Issue tracking for roadmap and priorities
- GitHub Discussions for community
- GitHub Actions for CI/CD
- Pull request templates and checks

**Design Communication**
- Figma variables map to code tokens
- Designer-developer alignment through shared token language
- Design specs in Figma accessibility files

**Content Standards**
- Content Style Guide included
- Component documentation with usage guidance
- Pattern examples with code and visuals

---

## Design Decisions & Foundations

### Token Naming Convention

All Salt theme tokens follow naming pattern:
```
--salt-{characteristic|foundation}-{context}-{property}
```

Examples:
- `--salt-actionable-cta-background` (CTA action background)
- `--salt-text-secondary-foreground` (secondary text color)
- `--salt-color-teal-500` (foundation color token)

### Prioritization Framework

Salt prioritizes work using this framework (most to least important):

1. Currently in progress
2. High occurrence across patterns from strategic partners
3. High business priority + Figma usage analytics
4. High business priority (without Figma analytics)
5. Medium occurrence across patterns
6. Medium business priority + analytics
7. Medium business priority (without analytics)
8. Low occurrence across patterns
9. Low business priority + analytics
10. Low business priority (without analytics)
11. Figma analytics only

### Design System Scope

Salt **intentionally does NOT create tokens for**:
- Every attribute of every component and state
- Every possible use case or variation

Instead, Salt provides tokens that capture:
- Overall design intent
- Support for high-quality interaction patterns
- Foundation for accessibility

This approach maintains:
- Manageability of token count
- Cohesive, systematic design
- Flexibility for component customization

### Accessibility-First Approach

**Core Principle**: Accessibility is a requirement, not a feature

**WCAG 2.1 AA Compliance**
- All components meet Web Content Accessibility Guidelines 2.1 Level AA
- Supports diverse assistive technologies and browsers
- Screen reader compatibility validated

**Supported AT Combinations**
| OS | Browser | Screen Reader |
|----|---------|---------------|
| Windows | Firefox | NVDA |
| Windows | Chrome | JAWS |
| macOS | Safari | VoiceOver |

**Shared Responsibility**
- Salt components include accessibility behaviors
- Product teams responsible for correct implementation
- Proper component usage ensures accessibility

---

## Theming System

### Theme Selection & Switching

**Available Themes**

1. **JPM Brand Theme** (Recommended)
   - J.P. Morgan's long-term visual style
   - Designed for CIB digital applications
   - Corporate brand-aligned
   - Improved accessibility
   - Default recommendation for new projects

2. **Legacy (UITK) Theme**
   - Predecessor system compatibility
   - Supports gradual migration
   - Maintains visual consistency during transitions
   - Eventually to be phased out

### Theme Implementation

**In React Code (JPM Brand)**
```jsx
import { SaltProviderNext } from "@salt-ds/core";
import "@salt-ds/theme/index.css";
import "@salt-ds/theme/css/theme-next.css";

<SaltProviderNext
  accent="teal"
  corner="rounded"
  headingFont="Amplitude"
  actionFont="Amplitude"
>
  {/* Components here */}
</SaltProviderNext>
```

**In Figma**
- Use variable mode "Theme" to switch between Legacy/Brand
- All components, patterns compatible with both themes
- Dev Mode displays code tokens matching implementation

### Theme Customization

**Configurable Aspects**
- Accent color (e.g., teal)
- Corner radius (rounded/sharp)
- Font family for headings (Amplitude/Open Sans)
- Font family for actions

**Density Switching**
- By screen size (breakpoints): Changes at viewport thresholds
- By device type: Mobile/tablet/desktop specific

### Token Alignment

Design tokens in Figma variables are set up to match Salt code tokens:
- Same naming structure
- Same values and relationships
- Single source of truth for design decisions
- Enables seamless designer-developer collaboration

---

## Summary of Key Takeaways

### What Makes Salt Unique

1. **Pattern-Driven**: Components + Patterns for real-world solutions
2. **Accessibility First**: WCAG 2.1 AA as core requirement
3. **Lightweight**: Minimal dependencies, vanilla CSS
4. **Flexible**: Token-driven, multi-theme, multi-density
5. **Composable**: Simple components designed to work together
6. **Open Source**: Apache 2.0, encouraging community contribution

### Design Philosophy in One Idea

> Small, quality components. Composable by design. Flexible theming. Accessibility first. Pattern-driven solutions.

### Implementation Approach

- React components with TypeScript
- CSS variables for styling
- Monorepo structure for scalability
- Storybook for development
- Chromatic for visual testing
- Figma for design collaboration

### For Developers

Use Salt to:
- Build accessible UI quickly
- Maintain consistency through tokens
- Customize through themes and density
- Leverage pre-built patterns for complex UX

### For Designers

Use Salt to:
- Design in Figma with built-in variables
- Maintain consistency with design tokens
- Support accessibility requirements
- Collaborate directly with developers through shared language

---

## JPM Brand Theme Implementation Guide

### Overview

Complete implementation example using JPM Brand theme with a persistent dark/light mode toggle button (always visible). The theme toggle uses Unicode symbols, ASCII art, or inline SVG—no external icon images.

### Installation

```bash
npm install @salt-ds/core @salt-ds/theme
```

### Theme Toggle Button Setup

#### 1. Theme Context Provider

Create `ThemeContext.tsx` for managing theme state globally:

```tsx
import React, { createContext, useContext, useState, useEffect } from 'react';

type ThemeMode = 'light' | 'dark';

interface ThemeContextType {
  mode: ThemeMode;
  toggleTheme: () => void;
}

const ThemeContext = createContext<ThemeContextType | undefined>(undefined);

export const ThemeProvider: React.FC<{ children: React.ReactNode }> = ({ children }) => {
  const [mode, setMode] = useState<ThemeMode>(() => {
    // Persist theme preference
    const saved = localStorage.getItem('salt-theme-mode') as ThemeMode | null;
    if (saved) return saved;
    
    // Respect system preference
    return window.matchMedia('(prefers-color-scheme: dark)').matches ? 'dark' : 'light';
  });

  useEffect(() => {
    localStorage.setItem('salt-theme-mode', mode);
    
    // Update document class for CSS variables
    if (mode === 'dark') {
      document.documentElement.classList.add('salt-theme-dark');
    } else {
      document.documentElement.classList.remove('salt-theme-dark');
    }
  }, [mode]);

  const toggleTheme = () => {
    setMode(prev => prev === 'light' ? 'dark' : 'light');
  };

  return (
    <ThemeContext.Provider value={{ mode, toggleTheme }}>
      {children}
    </ThemeContext.Provider>
  );
};

export const useTheme = () => {
  const context = useContext(ThemeContext);
  if (!context) {
    throw new Error('useTheme must be used within ThemeProvider');
  }
  return context;
};
```

#### 2. Theme Toggle Button Component

Create `ThemeToggle.tsx`:

```tsx
import React from 'react';
import { Button } from '@salt-ds/core';
import { useTheme } from './ThemeContext';
import styles from './ThemeToggle.module.css';

export const ThemeToggle: React.FC = () => {
  const { mode, toggleTheme } = useTheme();

  return (
    <Button
      onClick={toggleTheme}
      variant="secondary"
      className={styles.themeToggle}
      aria-label={`Switch to ${mode === 'light' ? 'dark' : 'light'} mode`}
      title={`Current: ${mode} mode`}
    >
      {mode === 'light' ? '🌙' : '☀️'}
    </Button>
  );
};
```

#### 3. Styling for Theme Toggle

Create `ThemeToggle.module.css`:

```css
.themeToggle {
  position: fixed;
  top: 16px;
  right: 16px;
  z-index: 1000;
  min-width: 44px;
  min-height: 44px;
  border-radius: 50%;
  font-size: 20px;
  display: flex;
  align-items: center;
  justify-content: center;
}

@media (max-width: 768px) {
  .themeToggle {
    top: 12px;
    right: 12px;
    min-width: 40px;
    min-height: 40px;
    font-size: 18px;
  }
}
```

#### 4. Main App Component

Create `App.tsx`:

```tsx
import React from 'react';
import { SaltProviderNext } from '@salt-ds/core';
import '@salt-ds/theme/index.css';
import '@salt-ds/theme/css/theme-next.css';
import { ThemeProvider, useTheme } from './ThemeContext';
import { ThemeToggle } from './ThemeToggle';
import styles from './App.module.css';

const AppContent: React.FC = () => {
  const { mode } = useTheme();

  return (
    <SaltProviderNext
      accent="teal"
      corner="rounded"
      headingFont="Amplitude"
      actionFont="Amplitude"
      className={mode === 'dark' ? 'salt-theme-dark' : 'salt-theme-light'}
    >
      <ThemeToggle />
      <div className={styles.container}>
        <h1>JPM Brand Theme Demo</h1>
        <p>Current theme: <strong>{mode}</strong></p>
      </div>
    </SaltProviderNext>
  );
};

export const App: React.FC = () => {
  return (
    <ThemeProvider>
      <AppContent />
    </ThemeProvider>
  );
};

export default App;
```

#### 5. Global Styles

Create `App.module.css`:

```css
.container {
  padding: 32px;
  max-width: 1200px;
  margin: 0 auto;
}

:root {
  color-scheme: light dark;
}

/* Light mode (default) */
:root {
  --app-bg-color: var(--salt-palette-snow);
  --app-text-color: var(--salt-palette-jet-100);
}

/* Dark mode */
:root.salt-theme-dark {
  --app-bg-color: var(--salt-palette-jet);
  --app-text-color: var(--salt-palette-snow);
}

body {
  background-color: var(--app-bg-color);
  color: var(--app-text-color);
  transition: background-color 0.2s ease, color 0.2s ease;
  font-family: 'Open Sans', sans-serif;
}

h1 {
  font-family: 'Amplitude', sans-serif;
}
```

### Theme Toggle Icon Options

**Option 1: Unicode Symbols** (Recommended - No External Dependencies)
```tsx
{mode === 'light' ? '🌙' : '☀️'}  // Moon and Sun emojis
{mode === 'light' ? '☀️' : '🌕'}   // Sun and Full Moon
{mode === 'light' ? '⭐' : '🌙'}   // Star and Moon
```

**Option 2: ASCII Art Symbols**
```tsx
{mode === 'light' ? '◐' : '◑'}    // Half circles
{mode === 'light' ? '◯' : '⭕'}   // Circles
```

**Option 3: Custom Inline SVG** (No External Images)
```tsx
const SunIcon = () => (
  <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor">
    <circle cx="12" cy="12" r="5" />
    <line x1="12" y1="1" x2="12" y2="3" />
    <line x1="12" y1="21" x2="12" y2="23" />
    <line x1="4.22" y1="4.22" x2="5.64" y2="5.64" />
    <line x1="18.36" y1="18.36" x2="19.78" y2="19.78" />
    <line x1="1" y1="12" x2="3" y2="12" />
    <line x1="21" y1="12" x2="23" y2="12" />
    <line x1="4.22" y1="19.78" x2="5.64" y2="18.36" />
    <line x1="18.36" y1="5.64" x2="19.78" y2="4.22" />
  </svg>
);

const MoonIcon = () => (
  <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor">
    <path d="M21 12.79A9 9 0 1 1 11.21 3 7 7 0 0 0 21 12.79z" />
  </svg>
);
```

### Light & Dark Mode Color Variables

**Light Mode (Default)**
```css
--salt-palette-snow: #ffffff              /* Main background */
--salt-palette-marble: #f5f5f5           /* Secondary background */
--salt-palette-limestone: #eeeeee        /* Tertiary background */
--salt-palette-jet-100: #1a1a1a          /* Main text */
--salt-palette-teal: #16758c             /* Accent color */
```

**Dark Mode**
```css
--salt-palette-jet: #0a0a0a              /* Main background */
--salt-palette-granite: #1f1f1f          /* Secondary background */
--salt-palette-leather: #2a2a2a          /* Tertiary background */
--salt-palette-snow: #ffffff             /* Text */
--salt-palette-teal: #48b6d6             /* Accent color (lighter) */
```

### Accessibility Checklist

- ✅ Theme toggle always visible and accessible
- ✅ Keyboard navigable (Tab to button, Space/Enter to activate)
- ✅ ARIA labels for screen readers
- ✅ Respects `prefers-color-scheme` media query
- ✅ Persists user preference in localStorage
- ✅ No flashing/flicker on page load
- ✅ Sufficient color contrast in both themes
- ✅ No external open-source icon images

### Best Practices

1. **Always Remember User Choice**
   - Save to localStorage
   - Check on app initialization

2. **Respect System Preference First**
   - Use `window.matchMedia('(prefers-color-scheme: dark)')`
   - Override only when user explicitly chooses

3. **Smooth Transitions**
   - Use CSS transitions for theme switching
   - Avoid jarring color changes

4. **Icon Consistency**
   - Use simple, recognizable symbols (emoji or inline SVG)
   - Keep same size in both modes
   - Ensure adequate contrast

5. **Performance**
   - Use CSS variables instead of JavaScript styling
   - Minimize re-renders on theme toggle

### Using Theme in Components

Any component can access the current theme:

```tsx
import { useTheme } from './ThemeContext';

export const MyComponent = () => {
  const { mode } = useTheme();
  
  return (
    <div className={mode === 'dark' ? 'dark-variant' : 'light-variant'}>
      Current mode: {mode}
    </div>
  );
};
```

---

## Responsive Layout by Default

### Breakpoint Strategy

Use mobile-first approach with breakpoints aligned to real-world device usage:

| Breakpoint | Name | Use Case |
|-----------|------|----------|
| 320px - 479px | `xs-mobile` | Small phones (portrait) |
| 480px - 767px | `sm-mobile` | Medium phones |
| 768px - 1023px | `md-tablet` | Tablets (portrait) |
| 1024px - 1365px | `lg-desktop` | Desktop/Laptops |
| 1366px+ | `xl-widescreen` | Large monitors |

### CSS Media Query Variables

Define in root CSS:

```css
:root {
  --breakpoint-xs: 320px;
  --breakpoint-sm: 480px;
  --breakpoint-md: 768px;
  --breakpoint-lg: 1024px;
  --breakpoint-xl: 1366px;
}

/* Mobile first - adjust for Salt DS density */
@media (min-width: 480px) {
  /* Small mobile & above */
}

@media (min-width: 768px) {
  /* Tablet & above */
}

@media (min-width: 1024px) {
  /* Desktop & above */
}

@media (min-width: 1366px) {
  /* Widescreen & above */
}
```

### Responsive Grid Layout

```tsx
import React from 'react';
import styles from './ResponsiveGrid.module.css';

export const ResponsiveGrid: React.FC<{ children: React.ReactNode }> = ({ children }) => {
  return (
    <div className={styles.grid}>
      {children}
    </div>
  );
};
```

**ResponsiveGrid.module.css:**

```css
/* Mobile first: 1 column */
.grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: var(--salt-spacing-300);
  padding: var(--salt-spacing-300);
}

/* Tablet: 2 columns */
@media (min-width: 768px) {
  .grid {
    grid-template-columns: repeat(2, 1fr);
    gap: var(--salt-spacing-400);
    padding: var(--salt-spacing-400);
  }
}

/* Desktop: 3 columns */
@media (min-width: 1024px) {
  .grid {
    grid-template-columns: repeat(3, 1fr);
    gap: var(--salt-spacing-500);
    padding: var(--salt-spacing-500);
  }
}

/* Widescreen: 4 columns */
@media (min-width: 1366px) {
  .grid {
    grid-template-columns: repeat(4, 1fr);
    gap: var(--salt-spacing-600);
  }
}
```

### Responsive Flexbox Layout

```tsx
import React from 'react';
import styles from './ResponsiveContainer.module.css';

interface ResponsiveContainerProps {
  children: React.ReactNode;
  align?: 'start' | 'center' | 'end';
  direction?: 'row' | 'column';
}

export const ResponsiveContainer: React.FC<ResponsiveContainerProps> = ({
  children,
  align = 'start',
  direction = 'row'
}) => {
  return (
    <div 
      className={styles.container}
      style={{
        '--align': align,
        '--direction': direction
      } as React.CSSProperties}
    >
      {children}
    </div>
  );
};
```

**ResponsiveContainer.module.css:**

```css
/* Mobile first: column layout, full width */
.container {
  display: flex;
  flex-direction: column;
  align-items: var(--align, start);
  gap: var(--salt-spacing-300);
  width: 100%;
  max-width: 100%;
}

/* Tablet & above: row layout with wrapping */
@media (min-width: 768px) {
  .container {
    flex-direction: row;
    flex-wrap: wrap;
    gap: var(--salt-spacing-400);
  }
}

/* Desktop & above: maintain row with consistent gaps */
@media (min-width: 1024px) {
  .container {
    gap: var(--salt-spacing-500);
  }
}
```

### Responsive Navigation

```tsx
import React, { useState } from 'react';
import { Button } from '@salt-ds/core';
import styles from './ResponsiveNav.module.css';

export const ResponsiveNav: React.FC = () => {
  const [isOpen, setIsOpen] = useState(false);

  return (
    <nav className={styles.nav}>
      <div className={styles.navHeader}>
        <span className={styles.logo}>JPM Design</span>
        <Button
          className={styles.hamburger}
          onClick={() => setIsOpen(!isOpen)}
          aria-label="Toggle menu"
          aria-expanded={isOpen}
        >
          ☰
        </Button>
      </div>

      <ul className={`${styles.navMenu} ${isOpen ? styles.open : ''}`}>
        <li><a href="#home">Home</a></li>
        <li><a href="#about">About</a></li>
        <li><a href="#services">Services</a></li>
        <li><a href="#contact">Contact</a></li>
      </ul>
    </nav>
  );
};
```

**ResponsiveNav.module.css:**

```css
/* Mobile first */
.nav {
  background-color: var(--salt-palette-snow);
  border-bottom: 1px solid var(--salt-palette-marble);
  padding: var(--salt-spacing-300);
}

.navHeader {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.logo {
  font-family: 'Amplitude', sans-serif;
  font-size: 20px;
  font-weight: bold;
}

/* Hamburger menu visible on mobile */
.hamburger {
  display: flex;
  background: none;
  border: none;
  font-size: 24px;
  cursor: pointer;
}

/* Hide menu by default on mobile */
.navMenu {
  display: none;
  list-style: none;
  padding: var(--salt-spacing-300) 0 0 0;
  flex-direction: column;
  gap: var(--salt-spacing-200);
}

/* Show menu when open */
.navMenu.open {
  display: flex;
}

.navMenu a {
  text-decoration: none;
  color: var(--salt-palette-jet-100);
  padding: var(--salt-spacing-200);
}

/* Tablet & above: horizontal menu */
@media (min-width: 768px) {
  .hamburger {
    display: none;
  }

  .navMenu {
    display: flex;
    flex-direction: row;
    gap: var(--salt-spacing-400);
    padding: 0;
  }
}
```

### Responsive Image & Hero Component

```tsx
import React from 'react';
import styles from './ResponsiveHero.module.css';

interface ResponsiveHeroProps {
  title: string;
  subtitle: string;
  bgColor?: string;
}

export const ResponsiveHero: React.FC<ResponsiveHeroProps> = ({
  title,
  subtitle,
  bgColor = 'teal'
}) => {
  return (
    <section className={styles.hero} style={{ '--bg-color': bgColor } as React.CSSProperties}>
      <div className={styles.content}>
        <h1 className={styles.title}>{title}</h1>
        <p className={styles.subtitle}>{subtitle}</p>
      </div>
    </section>
  );
};
```

**ResponsiveHero.module.css:**

```css
/* Mobile first: minimal padding */
.hero {
  background-color: var(--salt-palette-teal);
  padding: var(--salt-spacing-400);
  text-align: center;
  min-height: 200px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.content {
  width: 100%;
  max-width: 100%;
}

.title {
  font-family: 'Amplitude', sans-serif;
  font-size: 24px;
  margin: 0 0 var(--salt-spacing-200) 0;
  color: white;
}

.subtitle {
  font-size: 14px;
  margin: 0;
  color: rgba(255, 255, 255, 0.9);
}

/* Tablet & above */
@media (min-width: 768px) {
  .hero {
    padding: var(--salt-spacing-600);
    min-height: 300px;
  }

  .title {
    font-size: 32px;
  }

  .subtitle {
    font-size: 16px;
  }
}

/* Desktop & above */
@media (min-width: 1024px) {
  .hero {
    padding: var(--salt-spacing-800);
    min-height: 400px;
  }

  .title {
    font-size: 40px;
  }

  .subtitle {
    font-size: 18px;
  }
}
```

### Responsive Typography

```css
/* Mobile first: smaller text */
body {
  font-size: 14px;
  line-height: 1.5;
}

h1 {
  font-size: 24px;
}

h2 {
  font-size: 20px;
}

h3 {
  font-size: 18px;
}

/* Tablet: medium text */
@media (min-width: 768px) {
  body {
    font-size: 15px;
  }

  h1 {
    font-size: 32px;
  }

  h2 {
    font-size: 24px;
  }

  h3 {
    font-size: 20px;
  }
}

/* Desktop: larger text */
@media (min-width: 1024px) {
  body {
    font-size: 16px;
  }

  h1 {
    font-size: 40px;
  }

  h2 {
    font-size: 28px;
  }

  h3 {
    font-size: 22px;
  }
}
```

### Complete Responsive Layout Example

```tsx
import React from 'react';
import { SaltProviderNext } from '@salt-ds/core';
import '@salt-ds/theme/index.css';
import '@salt-ds/theme/css/theme-next.css';
import { ResponsiveNav } from './ResponsiveNav';
import { ResponsiveHero } from './ResponsiveHero';
import { ResponsiveGrid } from './ResponsiveGrid';
import { ResponsiveContainer } from './ResponsiveContainer';
import styles from './Layout.module.css';

export const ResponsiveApp: React.FC = () => {
  return (
    <SaltProviderNext
      accent="teal"
      corner="rounded"
      headingFont="Amplitude"
      actionFont="Amplitude"
    >
      <ResponsiveNav />
      <ResponsiveHero 
        title="Responsive by Default"
        subtitle="Built with Mobile-First Approach"
      />
      
      <div className={styles.mainContent}>
        <ResponsiveGrid>
          <Card title="Card 1" />
          <Card title="Card 2" />
          <Card title="Card 3" />
          <Card title="Card 4" />
        </ResponsiveGrid>
      </div>
    </SaltProviderNext>
  );
};

const Card: React.FC<{ title: string }> = ({ title }) => (
  <div style={{
    padding: 'var(--salt-spacing-400)',
    border: '1px solid var(--salt-palette-marble)',
    borderRadius: '4px',
    background: 'var(--salt-palette-snow)'
  }}>
    <h3 style={{ margin: '0 0 var(--salt-spacing-200) 0' }}>{title}</h3>
    <p>Responsive content that adapts to any screen size.</p>
  </div>
);
```

### Low Density by Default

**Low density** is recommended as the default for responsive, accessible applications. It provides optimal spacing and readability across all screen sizes.

#### Why Low Density?

- **Readability**: Generous spacing improves text legibility
- **Accessibility**: Larger touch targets (minimum 44px on mobile)
- **Responsive**: Scales better across device sizes
- **User Experience**: Less cramped interface feels more modern
- **Mobile-First**: Better starting point for small screens
- **Professional**: Financial applications benefit from spacious layouts

#### Setting Low Density

**In SaltProviderNext:**

```tsx
import React from 'react';
import { SaltProviderNext } from '@salt-ds/core';
import '@salt-ds/theme/index.css';
import '@salt-ds/theme/css/theme-next.css';

export const App: React.FC = () => {
  return (
    <SaltProviderNext
      accent="teal"
      corner="rounded"
      headingFont="Amplitude"
      actionFont="Amplitude"
      density="low"
    >
      {/* Your components here */}
    </SaltProviderNext>
  );
};
```

#### With Theme Toggle:

```tsx
import React from 'react';
import { SaltProviderNext } from '@salt-ds/core';
import { ThemeProvider, useTheme } from './ThemeContext';
import { ThemeToggle } from './ThemeToggle';

const AppContent: React.FC = () => {
  const { mode } = useTheme();

  return (
    <SaltProviderNext
      accent="teal"
      corner="rounded"
      headingFont="Amplitude"
      actionFont="Amplitude"
      density="low"
      className={mode === 'dark' ? 'salt-theme-dark' : 'salt-theme-light'}
    >
      <ThemeToggle />
      {/* Your responsive components */}
    </SaltProviderNext>
  );
};

export const App: React.FC = () => {
  return (
    <ThemeProvider>
      <AppContent />
    </ThemeProvider>
  );
};
```

#### Density Spacing Reference

**Low Density (Default)**

| Token | Value | Use Case |
|-------|-------|----------|
| `--salt-spacing-100` | 12px | Small gaps, component internals |
| `--salt-spacing-200` | 16px | Element spacing |
| `--salt-spacing-300` | 24px | Section spacing (default) |
| `--salt-spacing-400` | 32px | Component gaps |
| `--salt-spacing-500` | 40px | Major layout gaps |
| `--salt-spacing-600` | 48px | Large section spacing |

**Other Density Options** (for reference)

```tsx
<SaltProviderNext density="high">   {/* Compact: 4px base */}
<SaltProviderNext density="medium"> {/* Balanced: 8px base */}
<SaltProviderNext density="low">    {/* Spacious: 12px base */}
```

#### Responsive Density Strategy

For optimal responsiveness with low density:

```tsx
import React, { useEffect, useState } from 'react';
import { SaltProviderNext } from '@salt-ds/core';

type Density = 'high' | 'medium' | 'low';

export const ResponsiveApp: React.FC = () => {
  const [density, setDensity] = useState<Density>('low');

  useEffect(() => {
    const handleResize = () => {
      // Adjust density for very small screens if needed
      if (window.innerWidth < 480) {
        setDensity('high'); // Slightly more compact on small phones
      } else {
        setDensity('low');  // Low density on tablets & above
      }
    };

    window.addEventListener('resize', handleResize);
    handleResize();

    return () => window.removeEventListener('resize', handleResize);
  }, []);

  return (
    <SaltProviderNext
      accent="teal"
      corner="rounded"
      headingFont="Amplitude"
      actionFont="Amplitude"
      density={density}
    >
      {/* Your components adapt automatically */}
    </SaltProviderNext>
  );
};
```

#### Component Examples with Low Density

```tsx
import React from 'react';
import { Button, TextField, Checkbox } from '@salt-ds/core';

export const FormExample: React.FC = () => {
  return (
    <form style={{ padding: 'var(--salt-spacing-400)' }}>
      {/* Components automatically use low density spacing */}
      
      <TextField
        label="Full Name"
        placeholder="Enter your name"
        defaultValue=""
        style={{ marginBottom: 'var(--salt-spacing-300)' }}
      />

      <TextField
        label="Email"
        placeholder="Enter your email"
        defaultValue=""
        style={{ marginBottom: 'var(--salt-spacing-300)' }}
      />

      <Checkbox
        label="I agree to terms"
        defaultChecked={false}
        style={{ marginBottom: 'var(--salt-spacing-400)' }}
      />

      <Button>Submit</Button>
    </form>
  );
};
```

#### Visual Comparison

**Low Density Benefits:**
- ✅ More breathing room between elements
- ✅ Easier to tap on mobile (larger targets)
- ✅ Better visual hierarchy
- ✅ Improved readability on all screens
- ✅ Professional financial app appearance

**When to Override:**
- Data-heavy dashboards may benefit from medium density
- Very small screens (< 320px) might use high density
- Apply overrides selectively, not globally

#### CSS Variables with Low Density

Low density automatically applies these base values:

```css
/* Low Density CSS Variables */
--salt-spacing-25: 3px;
--salt-spacing-50: 6px;
--salt-spacing-100: 12px;
--salt-spacing-150: 18px;
--salt-spacing-200: 24px;
--salt-spacing-300: 36px;
--salt-spacing-400: 48px;
--salt-spacing-500: 60px;
--salt-spacing-600: 72px;

/* Use in custom styles */
.custom-card {
  padding: var(--salt-spacing-400);
  gap: var(--salt-spacing-300);
  border-radius: var(--salt-spacing-100);
}
```

---

### Responsive Best Practices

1. **Mobile First**
   - Start with mobile styles
   - Add complexity for larger screens
   - Progressive enhancement

2. **Flexible Spacing**
   - Use Salt DS spacing tokens
   - Adjust gaps for breakpoints
   - Consistent padding/margins

3. **Typography Scaling**
   - Adjust font sizes by breakpoint
   - Maintain hierarchy at all sizes
   - Readable line lengths (45-75 characters)

4. **Touch Targets**
   - Minimum 44x44px on mobile
   - Font size 16px+ prevents zoom on iOS
   - Adequate spacing for touch accuracy

5. **Images**
   - Use CSS `max-width: 100%`
   - srcset for different resolutions
   - Consider art direction at different sizes

6. **Testing**
   - Test at all breakpoints
   - Check mobile, tablet, desktop, wide
   - Use DevTools device emulation
   - Test real devices when possible

7. **Performance**
   - Minimize media query overhead
   - Use CSS Grid/Flexbox over calculations
   - Avoid unnecessary re-layouts
   - Optimize images for mobile

### Useful Responsive Utilities

```css
/* Hidden classes */
.hide-on-mobile { display: none; }
@media (min-width: 768px) { .hide-on-mobile { display: inherit; } }

.hide-on-tablet { display: inherit; }
@media (min-width: 768px) { .hide-on-tablet { display: none; } }

@media (min-width: 1024px) { .hide-on-tablet { display: inherit; } }

.hide-on-desktop { display: inherit; }
@media (min-width: 1024px) { .hide-on-desktop { display: none; } }

/* Aspect ratio container */
.aspect-ratio-16-9 {
  aspect-ratio: 16 / 9;
  overflow: hidden;
}

/* Responsive container queries (modern browsers) */
@supports (container-type: inline-size) {
  .container {
    container-type: inline-size;
  }

  @container (min-width: 400px) {
    /* Styles for containers >= 400px */
  }
}
```
