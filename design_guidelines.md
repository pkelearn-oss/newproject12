# Design Guidelines: Premium Dark Sora Video Downloader

## Design Approach

**Selected Framework**: Hybrid approach combining **Linear's dark aesthetic** + **Vercel's premium finishes** + **YouTube's media-focused interface**

This utility-focused application prioritizes clean functionality while delivering a premium dark experience. The design draws inspiration from modern developer tools and media platforms that excel at dark mode interfaces.

**Core Design Principles**:
- Premium darkness with depth and hierarchy
- Crystal-clear readability with high contrast
- Smooth, purposeful interactions
- Minimal distractions, maximum functionality

---

## Typography

**Font Stack**:
- **Primary**: Inter (headings, UI labels, buttons) - Clean, modern, excellent at small sizes
- **Secondary**: SF Mono / JetBrains Mono (URL displays, technical info) - Monospace for video URLs and file details

**Type Scale**:
- **Hero Heading**: 3xl-4xl, font-bold (Main app title)
- **Section Headings**: xl-2xl, font-semibold (Feature sections, download status)
- **Body Text**: base-lg, font-normal (Instructions, descriptions)
- **UI Labels**: sm, font-medium (Form labels, button text)
- **Technical Info**: xs-sm, font-mono (Video URLs, file sizes, timestamps)

---

## Layout System

**Spacing Primitives**: Use Tailwind units of **2, 4, 6, 8, 12, 16, 24** for consistent rhythm

**Container Structure**:
- **Max-width**: max-w-4xl for main content area (focused, not too wide)
- **Padding**: px-4 md:px-6 lg:px-8 (responsive horizontal spacing)
- **Vertical spacing**: py-8 md:py-12 lg:py-16 between major sections

**Grid System**:
- Single column layout for primary tool interface
- Two-column layout for feature comparisons or download history (grid-cols-1 md:grid-cols-2)
- Centered alignment for hero and main download form

---

## Color Strategy (Premium Dark Theme)

**Note**: Specific color values will be defined in the visual design phase. Focus on establishing hierarchy and contrast relationships:

**Background Layers** (establish depth):
- **Deep background**: Pure black or near-black base
- **Surface layer**: Slightly elevated dark gray
- **Card/Panel layer**: More elevated with subtle border
- **Accent surfaces**: Darkened brand color for emphasis

**Text Hierarchy**:
- **Primary text**: High contrast white/off-white (100% opacity)
- **Secondary text**: Muted gray (70% opacity)
- **Tertiary text**: Subtle gray (50% opacity)
- **Disabled text**: Very subtle gray (30% opacity)

**Interactive Elements**:
- **Primary action**: Vibrant accent color (download buttons)
- **Hover states**: Brightened version of base state
- **Focus rings**: Visible accent color outline (accessibility)
- **Success indicators**: Green accent for completed downloads
- **Error states**: Red accent for failures

**Borders & Dividers**:
- Subtle borders with low opacity (10-15%)
- Stronger borders for focused inputs (30-40%)

---

## Component Library

### Core Components

**Input Field (URL Entry)**:
- Large, prominent text input (h-14 md:h-16)
- Dark background with subtle border
- Placeholder text in muted color
- Focus state with accent color glow effect
- Monospace font for URL display
- Paste icon button integrated into input
- Clear/reset button when populated

**Primary Download Button**:
- Large, high-contrast button (h-12 md:h-14)
- Accent color background with subtle gradient
- Bold text with icon (download arrow)
- Disabled state when no URL entered
- Loading state with spinner animation
- Success state with checkmark feedback

**Video Preview Card**:
- Dark card with subtle elevation shadow
- Video thumbnail display (16:9 aspect ratio)
- Video metadata (duration, resolution, file size)
- Secondary actions (copy URL, preview)
- Glassmorphism effect for modern premium feel

**Download Quality Selector**:
- Radio button group or segmented control
- Options: "HD (No Watermark)" | "Standard (With Watermark)"
- Clear visual distinction between selected/unselected
- Premium toggle switch aesthetic

**Progress Indicator**:
- Linear progress bar with accent color
- Percentage display and estimated time remaining
- Download speed indicator
- Smooth, animated transitions

### Navigation & Header

**App Header**:
- Sticky top navigation (h-16 md:h-20)
- Logo/brand on left
- Optional dark/light theme toggle (future)
- Minimal, clean design

### Status & Feedback

**Download History Panel**:
- Collapsible section showing recent downloads
- Each entry: thumbnail, filename, timestamp, re-download action
- Session-based storage (no backend needed)
- Smooth expand/collapse animation

**Error Messages**:
- Inline error displays below input field
- Clear, actionable error text
- Red accent color for visibility
- Helpful suggestions for resolution

**Success Toast**:
- Top-right corner notification
- "Download complete!" with checkmark
- Auto-dismiss after 3 seconds
- Slide-in/fade-out animation

### Supporting Elements

**Feature Icons**:
- Use Heroicons (outline style for consistency)
- 20px-24px size for UI elements
- Accent color for active states
- Muted color for inactive

**Badges/Pills**:
- Small rounded badges for "No Watermark", "HD Quality"
- Accent background with high contrast text
- Subtle shadow for elevation

**Dividers**:
- Horizontal rules between sections (h-px with low opacity)
- Vertical dividers in segmented controls

---

## Page Structure

**Single-Page Application Layout**:

1. **Header Section** (h-16 to h-20):
   - App branding/logo
   - Tagline: "Download Sora AI Videos - Free & Fast"
   - Minimal, fixed position

2. **Hero/Primary Tool Section** (viewport-focused but not forced):
   - Centered layout (max-w-4xl)
   - Main heading: "Download Sora Videos Without Watermark"
   - Subheading with brief value proposition
   - URL input field (prominent, large)
   - Quality selector (HD/Standard)
   - Primary download button
   - Visual spacing: py-16 md:py-24

3. **Video Preview Section** (conditional - appears after URL entry):
   - Video thumbnail and metadata
   - Download progress indicator
   - Secondary actions

4. **How It Works Section** (py-12 md:py-16):
   - 3-step process with numbered icons
   - Grid layout: grid-cols-1 md:grid-cols-3 gap-8
   - Each step: icon, heading, brief description
   - Dark cards with subtle borders

5. **Features Section** (py-12 md:py-16):
   - 2-column grid on desktop: grid-cols-1 md:grid-cols-2 gap-6
   - Feature cards with icons, headings, descriptions
   - Premium benefits: "No Watermark", "HD Quality", "Fast Downloads", "100% Free"

6. **FAQ Section** (optional - py-12):
   - Accordion-style FAQ items
   - Common questions about usage, legality, formats
   - Collapsible panels with smooth animations

7. **Footer** (py-8):
   - Minimal footer with disclaimer
   - Links: Privacy, Terms, Contact
   - Copyright notice
   - Subtle top border divider

---

## Animations & Interactions

**Micro-interactions** (use sparingly):
- Button hover: Subtle scale (scale-105) + brightness increase
- Input focus: Smooth glow effect with accent color
- Card hover: Slight elevation increase (translate-y-1)
- Download progress: Smooth linear animation
- Toast notifications: Slide-in from top-right

**Transitions**:
- All interactive elements: transition-all duration-200
- Page sections: No scroll-based animations
- Loading states: Pulse or spinner animations

**Performance Priority**:
- Prefer CSS transitions over JavaScript animations
- Use transform/opacity for smooth 60fps animations
- Avoid layout-shifting animations

---

## Accessibility

- Maintain WCAG AAA contrast ratios for dark theme
- Focus states clearly visible with accent color rings
- Keyboard navigation fully supported
- Screen reader labels for all interactive elements
- Error messages programmatically associated with inputs
- Loading states announced to screen readers

---

## Images

**Hero Section Background** (optional):
- Abstract gradient mesh or subtle noise texture
- Very low opacity (5-10%) to maintain dark aesthetic
- Alternative: Pure black background with spotlight effect on main tool

**Video Thumbnails**:
- 16:9 aspect ratio placeholders
- Lazy loading for performance
- Fallback placeholder for failed loads

**No large hero images** - this is a tool-focused application where the primary interface (download form) is the hero element itself.

---

## Responsive Behavior

**Breakpoints**:
- Mobile: base (< 768px) - Single column, full-width inputs
- Tablet: md (768px+) - Slight increase in spacing, 2-column grids
- Desktop: lg (1024px+) - Optimal layout with max-w-4xl container

**Mobile Optimizations**:
- Larger touch targets (min h-12 for buttons)
- Full-width primary actions
- Simplified navigation
- Stack all grid layouts to single column

---

## Technical Notes

- Use Tailwind CSS utility classes for all styling
- Implement dark theme as default (no light mode initially)
- Glassmorphism effects: backdrop-blur-sm with semi-transparent backgrounds
- Box shadows: Use layered shadows for depth (shadow-lg, shadow-2xl)
- Border radius: Consistent rounded corners (rounded-lg for cards, rounded-full for pills)