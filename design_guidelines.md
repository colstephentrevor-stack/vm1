# VanishMe Design Guidelines

## Design Approach
**Selected Framework:** Design System Approach (Utility-Focused Application)

**Primary Influences:** Linear's clean dashboard aesthetics + Notion's data density + Stripe's trust-focused minimalism

**Core Principle:** Professional, privacy-first interface that prioritizes clarity, trust, and efficient workflow management over visual flair.

---

## Typography System

**Font Stack:**
- **Primary:** Inter (via Google Fonts CDN) - body text, UI elements
- **Monospace:** JetBrains Mono - status codes, email addresses, technical data

**Hierarchy:**
- Page Titles: text-3xl font-semibold (36px)
- Section Headers: text-xl font-semibold (20px)
- Card Titles: text-base font-medium (16px)
- Body Text: text-sm (14px)
- Metadata/Labels: text-xs text-gray-600 (12px)
- Code/Technical: font-mono text-xs

---

## Layout System

**Spacing Primitives:** Use Tailwind units of **2, 4, 6, 8, 12** consistently
- Component padding: p-6
- Section margins: mb-8
- Card spacing: gap-4
- Input fields: p-3
- Button padding: px-4 py-2

**Container Strategy:**
- Dashboard wrapper: max-w-7xl mx-auto px-6
- Form containers: max-w-2xl
- Table/list views: full width within max-w-7xl

---

## Component Library

### Navigation
- **Top Bar:** Fixed header with logo, admin indicator, logout button
- Height: h-16
- Minimalist horizontal navigation (Dashboard, Brokers, Activity Log)
- Current page indicated with border-b-2 accent

### Dashboard Cards
- White backgrounds (bg-white) with subtle border (border border-gray-200)
- Rounded corners: rounded-lg
- Shadow: shadow-sm
- Internal padding: p-6
- Card headers with icon + title + action button

### Data Tables
- Zebra striping for rows (alternate bg-gray-50)
- Sticky header: sticky top-0 bg-white
- Cell padding: px-4 py-3
- Status badges: inline pills with rounded-full px-3 py-1 text-xs font-medium
- Hover state: hover:bg-gray-50 for clickable rows

### Status Indicators
Visual state system using badges:
- **Pending:** Yellow/amber treatment
- **Sent:** Blue treatment
- **Awaiting Reply:** Purple treatment
- **Reminder Sent:** Orange treatment
- **Completed:** Green treatment
- **Unresponsive:** Red/gray treatment

### Forms
- Label above input: text-sm font-medium mb-2
- Input fields: border border-gray-300 rounded-md px-3 py-2
- Focus state: focus:ring-2 focus:ring-offset-1
- Field grouping: space-y-4
- Help text: text-xs text-gray-500 mt-1

### Buttons
- **Primary CTA:** Solid fill, font-medium, px-4 py-2 rounded-md
- **Secondary:** Outlined with border, bg-transparent
- **Tertiary/Ghost:** No border, subtle hover background
- All buttons: transition-colors duration-150

### Activity Timeline
- Vertical timeline with connecting line
- Event cards with timestamp, action type, and details
- Icons for each event type (mail sent, status change, reminder)
- Most recent at top

---

## Dashboard Layout Structure

**Main View (3-Column Grid on Desktop):**
1. **Statistics Panel** (3 metrics cards)
   - Total brokers contacted
   - Completed requests
   - Pending responses

2. **Active Requests Table**
   - Broker name, jurisdiction, status badge, last updated, actions
   - Sortable columns
   - Quick action buttons (resend, mark complete, view details)

3. **Recent Activity Feed** (Sidebar or bottom section)
   - Chronological event log
   - Compact card design

**Onboarding Form (Centered, Single Column):**
- Clear step indicator if multi-step
- Grouped fields with visual separation
- Prominent "Start Removal Process" CTA

**Broker Details Page:**
- Header with broker name, logo placeholder, jurisdiction
- Request timeline
- Email template preview
- Action buttons (send, remind, update status)

---

## Icons
**Library:** Heroicons (outline style via CDN)
- Navigation: menu, user, log-out
- Actions: paper-airplane (send), clock (reminder), check-circle (complete)
- Status: exclamation-circle, information-circle, x-circle
- Data: envelope, phone, map-pin

---

## Visual Hierarchy Principles
1. **Trust Signals:** Consistent spacing, professional typography, clear status communication
2. **Scannability:** Strong visual hierarchy in tables, distinct status badges, ample whitespace
3. **Workflow Focus:** Primary actions prominent, secondary actions accessible but not distracting
4. **Data Clarity:** Monospace for technical data, semantic grouping, clear labels

---

## Images
**No hero images required** - this is a utility dashboard application.

**Potential image use:**
- Empty states: illustrative graphics for "No requests yet"
- Broker logos: small favicons/logos in broker list (16x16 or 24x24)
- Success states: subtle illustration when removal process completes

---

## Accessibility & Interaction
- Keyboard navigation for all interactive elements
- Clear focus indicators (ring-2 with offset)
- ARIA labels for status badges and icon buttons
- High contrast ratios for text
- Disabled states clearly indicated with reduced opacity