# HealthWise Assistant - Design Guidelines

## Design Approach

**Selected Approach:** Design System-Based (Material Design 3 principles)
**Rationale:** Health applications require trust, clarity, and accessibility. Material Design provides excellent visual feedback, structured information hierarchy, and proven patterns for data-heavy interfaces.

**Reference Points:** Supplement Material Design with inspiration from successful health apps like MyFitnessPal (clear data presentation), Headspace (calming, trustworthy aesthetic), and Ada Health (conversational AI interface).

**Core Principles:**
- Trust & Professionalism: Clean layouts with clear information hierarchy
- Accessibility: High contrast, readable typography, clear interactive states
- Calm & Supportive: Generous spacing, organized content, non-overwhelming interface

---

## Typography

**Font Family:** 
- Primary: 'Inter' (Google Fonts) - UI elements, body text, forms
- Secondary: 'Poppins' (Google Fonts) - Headings, emphasis

**Scale:**
- Hero/Page Titles: text-4xl to text-5xl, font-semibold
- Section Headings: text-2xl to text-3xl, font-semibold  
- Card/Component Titles: text-lg to text-xl, font-medium
- Body Text: text-base, font-normal
- Small Text/Labels: text-sm, font-medium
- Medical Disclaimers: text-sm, font-medium (slightly elevated for visibility)

---

## Layout System

**Spacing Primitives:** Use Tailwind units of 2, 4, 6, 8, and 12
- Tight spacing: p-2, gap-2 (within components)
- Standard spacing: p-4, gap-4, m-4 (between elements)
- Comfortable spacing: p-6, gap-6 (cards, sections)
- Generous spacing: p-8, py-12 (major sections)

**Container Strategy:**
- Max width: max-w-7xl for main content
- Forms/Chat: max-w-2xl for optimal readability
- Centered layouts with mx-auto

**Grid System:**
- Dashboard: 2-column on desktop (lg:grid-cols-2), stack on mobile
- Profile cards: 3-column grid for health metrics (md:grid-cols-3)
- Single column for chat interface and forms

---

## Component Library

### Authentication Pages
- Centered card layout (max-w-md)
- Logo at top
- Social login buttons (Google) with icons
- Divider with "or" text
- Email/password form fields
- Clear CTAs for sign in/sign up toggle
- Footer link to switch between login/signup

### Dashboard
- Top navigation bar with logo, user avatar, logout
- Main content area split into sections:
  - Profile summary card (left column)
  - Quick actions card (medication reminders, new consultation)
  - Recent consultations list (right column)
- 3-column metrics display for key health stats (grid-cols-3)

### Profile Management
- Form layout with clear sections
- Input fields: text-base, p-3, rounded-lg borders
- Section headers: text-xl, mb-4
- Labels: text-sm, mb-2, font-medium
- Save button: prominent, bottom-right or full-width on mobile
- Health indicators in grid format (2-3 columns)

### AI Chat Interface
- Full-height layout with messages container
- Message bubbles:
  - User messages: right-aligned, rounded-2xl, p-4
  - AI responses: left-aligned, rounded-2xl, p-4
  - Medical disclaimer: border-l-4 accent, p-3, text-sm, italic
- Input area: fixed bottom, p-4, with send button
- Chat history scrollable with generous padding between messages (gap-4)

### Medication Reminders
- Card-based layout with list of reminders
- Each reminder card:
  - Medication name: text-lg, font-semibold
  - Time/frequency: text-sm
  - Toggle switch for enable/disable
  - Edit/delete icons (right side)
- Add new reminder: prominent button at top
- Modal for editing: centered, max-w-lg, form inputs

### Medical Disclaimer Component
- Border-left accent indicator (border-l-4)
- Icon (warning/info) from Heroicons
- Text: text-sm, slightly emphasized
- Appears in: all AI responses, symptom analysis results

### Navigation
- Top navbar: h-16, flex items-center, px-6
- Logo: left
- Navigation links: center (Dashboard, Profile, Consultations, Reminders)
- User menu: right (avatar dropdown)
- Mobile: hamburger menu, slide-out drawer

---

## Asset Guidelines

**Icons:** Heroicons (via CDN)
- Use outline style for navigation, buttons
- Use solid style for active states, emphasis
- Size: w-5 h-5 for inline, w-6 h-6 for standalone

**Images:**
- Logo: HealthWise branding in header
- No large hero image needed (utility-focused app)
- User avatars: rounded-full, w-10 h-10 (small), w-16 h-16 (profile)
- Placeholder illustrations for empty states (e.g., no consultations yet)

**Fonts:** 
- Inter: weights 400, 500, 600
- Poppins: weights 500, 600
- Load via Google Fonts CDN

---

## Page-Specific Layouts

### Login/Signup Page
- Centered card (max-w-md)
- Minimal layout, focus on form
- Logo above card
- No distracting backgrounds, clean and trustworthy

### Dashboard
- 2-column layout (lg:grid-cols-2, gap-6)
- Left: Profile card + Quick metrics (grid-cols-3)
- Right: Recent activity + Upcoming reminders
- Full-width welcome header at top

### Profile Page
- Single column form (max-w-2xl, mx-auto)
- Grouped sections: Personal Info, Health Metrics, Preferences
- Each section: p-6, mb-6, rounded-lg, elevated card

### Chat/Consultation Page
- Full-height conversation area
- Messages with appropriate spacing (gap-4)
- Fixed input at bottom
- Disclaimer appears after each AI response

### Reminders Page
- Grid of reminder cards (md:grid-cols-2, gap-4)
- Each card shows medication details, schedule, toggle
- Add button: top-right, prominent

---

## Animations

**Minimal, Purposeful:**
- Button hover: subtle scale (hover:scale-105)
- Card hover: slight shadow increase (transition-shadow)
- Modal/drawer entrance: slide-in (transform transitions)
- Loading states: simple spinner, no elaborate animations
- Message appearance: subtle fade-in

---

## Accessibility

- All form inputs: proper labels, aria-labels
- Focus states: visible outline on all interactive elements
- Color contrast: ensure all text meets WCAG AA standards
- Keyboard navigation: full support for all features
- Screen reader text for icons and visual-only elements
- Medical disclaimers: high visibility, clear typography