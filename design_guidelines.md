# BuyWise Global - Design Guidelines

## Design Approach

**Selected System**: Material Design 3 (Mobile-First)
**Rationale**: Utility-focused app requiring fast, efficient decision-making with clear visual feedback. Material Design provides robust mobile patterns, excellent data visualization, and immediate recognition for international users.

**Design Principles**:
1. **Speed First**: Every element serves immediate decision-making
2. **Thumb-Friendly**: All interactive elements optimized for one-handed mobile use
3. **High Contrast**: Maximum legibility in bright retail environments
4. **Minimal Friction**: Maximum 3 taps from camera to verdict

---

## Core Design Elements

### A. Typography

**Font Family**: Roboto (via Google Fonts CDN)

**Hierarchy**:
- **Display (Verdict)**: Roboto Bold, 32px/40px - Used for "COMPRE AGORA" / "NÃO COMPRE"
- **Headline (Price)**: Roboto Medium, 24px/32px - Product prices, savings amounts
- **Title (Product Name)**: Roboto Medium, 20px/28px - Identified product name
- **Body (Details)**: Roboto Regular, 16px/24px - Conversion rates, marketplace names
- **Label (Metadata)**: Roboto Medium, 14px/20px - Field labels, secondary info
- **Caption**: Roboto Regular, 12px/16px - Timestamps, disclaimers

---

### B. Layout System

**Spacing Primitives**: Tailwind units 2, 4, 6, 8, 12, 16
- **Micro spacing**: p-2, gap-2 (buttons, tight groups)
- **Component padding**: p-4, p-6 (cards, containers)
- **Section spacing**: py-8, py-12 (screen sections)
- **Major spacing**: mb-16, mt-16 (screen divisions)

**Grid System**:
- **Mobile Container**: px-4 (16px edge margins)
- **Max Content Width**: max-w-md mx-auto (448px centered)
- **Touch Targets**: Minimum h-12 (48px) for all interactive elements
- **Safe Zones**: pb-20 for bottom navigation clearance

---

### C. Component Library

### Navigation
**Bottom Navigation Bar** (Fixed position):
- Three primary actions: Camera, History (future), Settings
- Camera action: Prominent center button with h-16 w-16 circular treatment
- Icons from Heroicons (outline style)
- Active state: Filled icon variant

### Camera Screen
**Camera Interface**:
- Full viewport camera view (h-screen)
- Floating action button (FAB): Positioned bottom-center, mb-24
- FAB specs: h-16 w-16, rounded-full, with camera icon
- Gallery access: Small button top-right corner (h-12 w-12)
- Country selector: Top-left overlay chip showing flag + currency code

**Capture Controls**:
- Primary capture button: h-20 w-20 circular, prominent drop shadow
- Flash toggle: h-10 w-10, top-right position
- Grid overlay toggle: h-10 w-10, near flash

### Processing Screen
**Loading State**:
- Centered spinner: h-12 w-12, Material Design circular progress
- Status text: Below spinner, mb-4
- Captured image preview: Thumbnail mt-8, max-h-32, rounded-lg
- Progress stages: "Identificando produto..." → "Consultando preços..." → "Calculando..."

### Result/Verdict Screen
**Verdict Card** (Hero Component):
- Full-width card with rounded-t-3xl, shadow-2xl
- Verdict banner: py-8, bold typography, full-width
  - Success (Compre): Background green gradient
  - Warning (Não Compre): Background red gradient
- Primary CTA button with backdrop blur if over image

**Price Comparison Section**:
- Two-column layout: "Preço Local" vs "Preço no Brasil"
- Price values: Large, bold typography (24px)
- Conversion rate: Small text below local price
- Savings calculation: Highlighted in accent container

**Product Details Card**:
- Product image: aspect-square, max-h-48, rounded-lg, mb-4
- Product name: Title typography, mb-2
- Confidence indicator: Progress bar showing AI confidence (h-2)

**Marketplace Results**:
- List of 3 cards, gap-4
- Each card: Marketplace logo + name + price + link icon
- Cards: p-4, rounded-lg, border treatment
- "Ver produto" links: External link icon (Heroicons)

### Forms & Inputs
**Country Configuration**:
- Modal overlay with rounded-t-3xl sheet
- Search input: h-12, rounded-full, with search icon
- Country list: Grid of flag cards (grid-cols-3 gap-4)
- Selected state: Border accent, scale-105 transform

**General Input Pattern**:
- Height: h-12 for text inputs
- Padding: px-4
- Border radius: rounded-lg
- Focus state: Ring treatment (ring-2)

### Buttons
**Primary Action**:
- Height: h-12, px-8
- Border radius: rounded-full
- Typography: Roboto Medium, 16px
- Minimum width: min-w-32

**Secondary Action**:
- Height: h-10, px-6
- Border radius: rounded-lg
- Outline variant with 2px border

**Icon Buttons**:
- Size: h-10 w-10 for standard, h-12 w-12 for prominent
- Rounded: rounded-full
- Icon size: 20px for standard, 24px for prominent

### Data Display
**Price Cards**:
- Padding: p-6
- Border radius: rounded-xl
- Shadow: shadow-md
- Currency symbol: Positioned before amount
- Conversion rate: Caption typography, opacity-70

**Comparison Table**:
- Row height: h-16
- Dividers: 1px border between rows
- Alternating subtle background for readability

### Overlays
**Modal Sheets** (Bottom):
- Rounded top corners: rounded-t-3xl
- Drag handle: w-12 h-1, rounded-full, centered, mt-4
- Content padding: p-6

**Toast Notifications**:
- Fixed bottom position: bottom-20 (above nav)
- Width: mx-4 (edge margins)
- Height: min-h-12, px-4 py-3
- Border radius: rounded-lg
- Shadow: shadow-xl
- Auto-dismiss: 3 seconds

---

### D. Animations

**Use Sparingly**:
- Camera shutter: 150ms flash overlay on capture
- Verdict reveal: 300ms slide-up card entrance
- Loading spinner: Continuous rotation
- Toast enter/exit: 200ms slide-up/fade
- No scroll-based animations
- No complex page transitions

---

## Images

**Required Images**:

1. **Empty State Illustration** (Camera screen, first launch):
   - SVG illustration of phone taking photo of product
   - Placement: Centered, before camera activation
   - Size: max-w-64, mx-auto
   - Style: Line art, simple 2-color

2. **Product Placeholder** (Processing/Result):
   - Generic product box icon
   - Used when product image unavailable
   - Size: 192x192px
   - Style: Minimal outline icon

3. **Marketplace Logos** (Result screen):
   - Amazon Brasil, Mercado Livre, Magazine Luiza logos
   - Size: 32x32px
   - Format: SVG preferred, PNG fallback
   - Placement: Inline with marketplace name in result cards

**No Large Hero Image**: This is a utility app - camera view and product images provide all visual context needed.

---

## Critical Mobile Patterns

- **Thumb Zone Optimization**: Primary actions within bottom third of screen
- **Tap Targets**: Minimum 48x48px (h-12 w-12)
- **Visual Feedback**: Immediate visual response to all taps (<100ms)
- **Error States**: Clear, actionable error messages with retry buttons
- **Network Awareness**: Show connectivity status, graceful offline handling
- **Gesture Support**: Swipe to dismiss modals, pull to refresh camera