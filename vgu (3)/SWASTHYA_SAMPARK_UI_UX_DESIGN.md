# Swasthya SAMPARK - UI/UX Design Specification

## Executive Summary

**Swasthya SAMPARK** is a government-style healthcare platform designed to integrate Digital Health ID (ABHA-like), medical records management, doctor & hospital dashboards, and emergency SOS with ambulance optimization. This document outlines the complete UI/UX design system, page layouts, interaction patterns, and accessibility considerations.

---

## 1. Design System

### 1.1 Color Palette

#### Primary Colors
- **Primary Blue**: `#0066CC` (Trust, reliability, healthcare)
  - Used for: Primary CTAs, links, active states, headers
  - Hover: `#0052A3`
  - Active: `#003D7A`
  
- **Primary Green**: `#00A86B` (Health, safety, positive actions)
  - Used for: Success states, emergency confirmations, health indicators
  - Hover: `#008A57`
  - Active: `#006B44`

#### Secondary Colors
- **Secondary Blue**: `#4A90E2` (Supporting elements, secondary actions)
- **Teal**: `#00B8A9` (Information, neutral actions)
- **Soft Blue**: `#E8F4F8` (Backgrounds, subtle highlights)

#### Neutral Colors
- **Text Primary**: `#1A1A1A` (Headings, primary text)
- **Text Secondary**: `#4A4A4A` (Body text, descriptions)
- **Text Tertiary**: `#757575` (Placeholders, helper text)
- **Border**: `#E0E0E0` (Card borders, dividers)
- **Background**: `#FFFFFF` (Main background)
- **Background Secondary**: `#F8F9FA` (Alternate sections, cards)
- **Background Tertiary**: `#F0F2F5` (Subtle backgrounds)

#### Semantic Colors
- **Success**: `#00A86B` (Completed actions, positive feedback)
- **Warning**: `#FF9800` (Caution, pending states)
- **Error**: `#E53935` (Errors, critical alerts, emergency)
- **Info**: `#2196F3` (Informational messages)

#### Emergency-Specific Colors
- **Emergency Red**: `#DC3545` (SOS button, critical alerts)
  - Pulsing animation: `rgba(220, 53, 69, 0.3)`
- **Emergency Background**: `#FFF5F5` (Emergency context backgrounds)

### 1.2 Typography

#### Font Family
- **Primary**: `'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif`
  - Modern, highly readable, excellent for digital interfaces
- **Monospace**: `'SF Mono', 'Monaco', 'Courier New', monospace`
  - Health IDs, codes, technical data

#### Type Scale
- **H1 - Hero**: `48px / 56px` (600 weight) - Landing page headlines
- **H2 - Page Title**: `36px / 44px` (600 weight) - Page headers
- **H3 - Section**: `28px / 36px` (600 weight) - Section headers
- **H4 - Subsection**: `22px / 28px` (600 weight) - Card titles
- **H5 - Card Title**: `18px / 24px` (600 weight) - Card headers
- **Body Large**: `18px / 28px` (400 weight) - Important body text
- **Body**: `16px / 24px` (400 weight) - Standard body text
- **Body Small**: `14px / 20px` (400 weight) - Secondary text
- **Caption**: `12px / 16px` (400 weight) - Labels, timestamps
- **Button**: `16px / 24px` (500 weight) - Button text
- **Label**: `14px / 20px` (500 weight) - Form labels

#### Typography Hierarchy
- Clear visual hierarchy with consistent spacing
- Minimum contrast ratio: 4.5:1 for body text, 3:1 for large text (WCAG AA)
- Line height: 1.5x for body text, 1.2x for headings

### 1.3 Spacing System

Based on 8px grid system:
- **XS**: `4px` - Tight spacing, icon padding
- **S**: `8px` - Small gaps, compact layouts
- **M**: `16px` - Standard spacing, card padding
- **L**: `24px` - Section spacing, larger gaps
- **XL**: `32px` - Major section breaks
- **XXL**: `48px` - Page-level spacing
- **XXXL**: `64px` - Hero sections, large breaks

### 1.4 Grid System

- **Desktop**: 12-column grid, max-width `1440px`, gutter `24px`
- **Tablet**: 8-column grid, max-width `1024px`, gutter `16px`
- **Mobile**: 4-column grid, max-width `100%`, gutter `16px`
- **Container Padding**: `24px` desktop, `16px` tablet/mobile

### 1.5 Border Radius

- **Small**: `4px` - Buttons, small elements
- **Medium**: `8px` - Cards, inputs (default)
- **Large**: `12px` - Large cards, modals
- **XLarge**: `16px` - Hero sections, special cards
- **Full**: `50%` - Avatars, circular elements

### 1.6 Shadows

- **Subtle**: `0 1px 2px rgba(0, 0, 0, 0.04)` - Subtle elevation
- **Small**: `0 2px 4px rgba(0, 0, 0, 0.08)` - Cards, inputs
- **Medium**: `0 4px 8px rgba(0, 0, 0, 0.12)` - Elevated cards, dropdowns
- **Large**: `0 8px 16px rgba(0, 0, 0, 0.16)` - Modals, popovers
- **Emergency**: `0 0 0 4px rgba(220, 53, 69, 0.2)` - Emergency button glow

### 1.7 Component Specifications

#### Buttons

**Primary Button**
- Background: Primary Blue `#0066CC`
- Text: White `#FFFFFF`
- Padding: `12px 24px`
- Border radius: `8px`
- Font: 16px, 500 weight
- Hover: Darker blue, slight scale (1.02x)
- Active: Pressed state, darker
- Disabled: `#E0E0E0` background, `#9E9E9E` text, no interaction

**Secondary Button**
- Background: Transparent
- Border: `2px solid #0066CC`
- Text: Primary Blue `#0066CC`
- Same padding and radius as primary
- Hover: Light blue background `#E8F4F8`

**Emergency Button (SOS)**
- Background: Emergency Red `#DC3545`
- Text: White
- Size: Larger (min `56px` touch target)
- Pulsing animation: 2s infinite
- Fixed position: Bottom-right on mobile, prominent on desktop
- Icon: White cross/plus icon, `24px`

**Ghost Button**
- Background: Transparent
- Text: Primary Blue
- Hover: Light background
- Used for tertiary actions

#### Cards

- Background: White `#FFFFFF`
- Border: `1px solid #E0E0E0`
- Border radius: `12px`
- Padding: `24px`
- Shadow: Small shadow
- Hover: Slight elevation (medium shadow)
- Spacing between cards: `16px` mobile, `24px` desktop

#### Input Fields

- Height: `48px` (touch-friendly)
- Border: `1px solid #E0E0E0`
- Border radius: `8px`
- Padding: `12px 16px`
- Font: 16px body
- Focus: `2px solid #0066CC`, remove default outline
- Error: `2px solid #E53935`
- Placeholder: `#757575`
- Label: Above input, `14px`, `500 weight`, `8px` margin-bottom

#### Tables

- Header: Background `#F8F9FA`, text `600 weight`, `14px`
- Rows: Alternating `#FFFFFF` and `#F8F9FA`
- Border: `1px solid #E0E0E0` between rows
- Padding: `12px 16px`
- Hover: Light blue highlight `#E8F4F8`

---

## 2. Page Layouts & Wireframes

### 2.1 Landing Page

#### Header/Navigation
- **Height**: `72px`
- **Background**: White with subtle shadow
- **Layout**:
  - Left: Logo + "Swasthya SAMPARK" text (24px, bold)
  - Center: Navigation links (hidden on mobile, hamburger menu)
    - Features
    - How It Works
    - About
  - Right: "Patient Login" (secondary button) + "Hospital Login" (primary button)
- **Sticky**: Yes, remains visible on scroll

#### Hero Section
- **Height**: `600px` desktop, `500px` mobile
- **Background**: Gradient from `#E8F4F8` to `#FFFFFF`
- **Layout**: Two-column on desktop, stacked on mobile
  - **Left Column (60%)**:
    - Headline: "Connected Health Records. Faster Emergency Response." (H1, 48px)
    - Subtext: "Access your ABHA-linked health records instantly. AI-powered emergency response system ensures faster ambulance dispatch when every second counts." (Body Large, 18px, text-secondary)
    - CTA Buttons (horizontal, `16px` gap):
      - Primary: "Access Health ID" (large, `16px 32px`)
      - Secondary: "Learn More" (ghost button)
    - Trust indicators: "✓ Government Verified | ✓ HIPAA Compliant | ✓ 10M+ Users"
  - **Right Column (40%)**:
    - Illustration/Image: Healthcare professionals, digital health concept
    - Optional: Animated health ID card preview

#### Feature Cards Section
- **Title**: "Everything You Need for Better Healthcare" (H2, centered)
- **Layout**: 4-column grid desktop, 2-column tablet, 1-column mobile
- **Card Structure** (each):
  - Icon: `64px` circular icon, colored background
  - Title: H4, `22px`
  - Description: Body, `16px`, text-secondary
  - Link: "Learn more →" (text link, primary blue)

**Feature Cards:**
1. **Digital Health ID**
   - Icon: ID card with checkmark (blue)
   - Title: "Your Digital Health Identity"
   - Description: "ABHA-linked unique health ID. Access records anywhere, anytime."

2. **Secure Medical Records**
   - Icon: Locked document (green)
   - Title: "Secure Medical Records"
   - Description: "End-to-end encrypted. Your data, your control."

3. **Emergency SOS**
   - Icon: Emergency cross (red)
   - Title: "Instant Emergency Response"
   - Description: "One-tap SOS. AI-optimized ambulance dispatch."

4. **Smart Ambulance Dispatch**
   - Icon: Ambulance with location (teal)
   - Title: "Smart Ambulance Dispatch"
   - Description: "Location-based routing. Fastest response time."

#### How It Works Section
- **Background**: `#F8F9FA`
- **Title**: "How It Works" (H2, centered)
- **Layout**: 4-step horizontal flow (desktop), vertical (mobile)
- **Step Structure**:
  - Number badge: Circular, `48px`, primary blue background, white number
  - Title: H4
  - Description: Body text
  - Visual: Icon or illustration
- **Steps**:
  1. **Create Health ID**: Register with Aadhaar/Phone
  2. **Link Records**: Connect with hospitals and clinics
  3. **Access Anytime**: View records on any device
  4. **Emergency Ready**: SOS button always available

#### Footer
- **Background**: `#1A1A1A`
- **Text Color**: `#FFFFFF`
- **Layout**: 4-column desktop, 2-column tablet, 1-column mobile
- **Sections**:
  - **About**: Platform description, mission
  - **Quick Links**: Features, How It Works, FAQ
  - **Legal**: Privacy Policy, Terms of Service, Data Protection
  - **Contact**: Support email, helpline, social media
- **Bottom Bar**: Copyright, "Powered by Government of India" badge

---

### 2.2 Patient Dashboard

#### Layout Structure
- **Header**: Same as landing page, with user name and avatar dropdown
- **Sidebar** (Desktop only, `280px` width):
  - User profile card (top)
  - Navigation menu
  - Logout button (bottom)
- **Main Content Area**: `calc(100% - 280px)` desktop, full-width mobile
- **Emergency SOS Button**: Fixed bottom-right, `64px` circle, always visible

#### User Profile Card (Sidebar)
- **Background**: White card
- **Content**:
  - Avatar: `80px` circle, user initial or photo
  - Name: H4, `22px`
  - Health ID: Monospace, `14px`, primary blue
  - QR Code: `120px` square, centered
  - "View Full Profile" link

#### Navigation Menu (Sidebar)
- **Items**:
  - Dashboard (active state: blue background, white text)
  - My Health Records
  - Emergency History
  - Settings
  - Help & Support
- **Style**: List items, `16px` padding, hover state

#### Main Dashboard Content

**Health ID Card Section** (Top)
- **Card**: Large card, `24px` padding
- **Layout**: Two-column
  - **Left**: 
    - Health ID display: Large, monospace, `24px`
    - QR Code: `200px` square
    - "Download QR" button
  - **Right**:
    - Personal Details:
      - Name
      - Date of Birth
      - Phone
      - Address
    - "Edit Profile" button (secondary)

**Quick Actions** (Below Health ID)
- **Grid**: 3-column desktop, 2-column tablet, 1-column mobile
- **Action Cards**:
  1. "View All Records" - Icon + text
  2. "Share Health ID" - Icon + text
  3. "Download Records" - Icon + text

**Medical History Timeline** (Main Section)
- **Title**: "Medical History" (H3)
- **Layout**: Vertical timeline
- **Timeline Item**:
  - Date badge: Left side, `80px` width
  - Content card: Right side, white card
  - Connector line: Vertical line between items
- **Card Content**:
  - Date: `14px`, text-tertiary
  - Hospital/Doctor: H5, `18px`
  - Diagnosis: Body text
  - Actions: "View Details", "Download Report" (text links)

**Empty State** (No Records)
- **Icon**: Large document icon, `64px`, gray
- **Text**: "No medical records yet"
- **Subtext**: "Your records will appear here once linked with hospitals"
- **CTA**: "Link Hospital" button

#### Emergency SOS Button
- **Position**: Fixed, bottom-right
- **Size**: `64px` circle (mobile), `72px` (desktop)
- **Style**: Red background, white cross icon
- **Animation**: Pulsing glow (2s infinite)
- **Accessibility**: Large touch target, always visible, high contrast

---

### 2.3 Doctor Dashboard

#### Layout Structure
- **Header**: Same navigation, with doctor name and specialization
- **No Sidebar**: Full-width layout for data efficiency
- **Main Content**: Grid-based, data-dense

#### Top Search Bar
- **Width**: Full width, `72px` height
- **Layout**:
  - Search input: `60%` width, large, `48px` height
  - Placeholder: "Search by Health ID or Patient Name"
  - Search button: Primary button, `48px` height
  - "Advanced Search" link: Right side

#### Patient Search Results
- **Table Layout** (when results shown):
  - Columns: Health ID, Name, Age, Last Visit, Actions
  - Row height: `64px`
  - Hover: Light highlight
  - Click: Navigate to patient detail

#### Patient Detail View (After Selection)

**Patient Summary Card** (Top)
- **Layout**: Two-column
  - **Left**: 
    - Patient photo/avatar
    - Name, Age, Gender
    - Health ID (monospace)
  - **Right**:
    - Key vitals (if available)
    - Allergies (red badge if present)
    - Emergency contact

**Tab Navigation**
- **Tabs**: Horizontal, under summary card
  - Prescriptions (default)
  - Lab Reports
  - Diagnosis History
  - All Records
- **Active Tab**: Blue underline, `2px`, primary blue

**Tab Content Areas**

**Prescriptions Tab**:
- **Table**:
  - Columns: Date, Doctor, Medicines, Dosage, Duration, Status
  - Sortable headers
  - Row actions: View, Edit, Print

**Lab Reports Tab**:
- **Card Grid**: 3-column
- **Card**:
  - Test name (H5)
  - Date
  - Status badge (Completed/Pending)
  - "View Report" button
  - "Download PDF" link

**Diagnosis History Tab**:
- **Timeline Layout**: Similar to patient dashboard
- **Card**:
  - Date
  - Diagnosis (H5)
  - Symptoms
  - Treatment
  - Doctor name

**Add New Record Form** (Modal or Side Panel)
- **Trigger**: "Add Record" button (primary, top-right)
- **Form Fields**:
  - Date (date picker)
  - Symptoms (textarea, `120px` height)
  - Diagnosis (text input)
  - Medicines (multi-input or textarea)
  - Lab Report (file upload)
  - Prescription (file upload)
  - Treatment Status (dropdown)
- **Actions**: "Save" (primary), "Cancel" (secondary)

#### Empty States
- **No Patient Selected**: 
  - Icon: Search icon, `64px`
  - Text: "Search for a patient to view records"
- **No Records**: 
  - Icon: Document icon
  - Text: "No records found for this patient"
  - CTA: "Add First Record"

---

### 2.4 Hospital Admin Dashboard

#### Layout Structure
- **Header**: Hospital name, admin name, notifications icon
- **Sidebar**: Navigation menu (similar to patient dashboard)
- **Main Content**: Dashboard widgets and analytics

#### Overview Cards (Top Row)
- **Grid**: 4-column desktop, 2-column tablet, 1-column mobile
- **Card Structure**:
  - Icon: `48px`, colored background
  - Number: Large, `36px`, bold
  - Label: `14px`, text-secondary
  - Trend indicator: Up/down arrow with percentage

**Cards**:
1. **Total Doctors**: Blue icon, doctor count
2. **Total Patients**: Green icon, patient count
3. **Emergency Cases**: Red icon, active emergencies
4. **Response Time**: Teal icon, average minutes

#### Charts Section (Middle)
- **Layout**: Two-column desktop, stacked mobile
- **Left Chart**: Emergency Cases Over Time (Line chart)
  - X-axis: Last 30 days
  - Y-axis: Number of cases
  - Interactive: Hover for details
- **Right Chart**: Ambulance Response Metrics (Bar chart)
  - Average response time by day
  - Target line overlay

#### Doctor Management Section
- **Title**: "Doctor Management" (H3)
- **Actions Bar**: 
  - "Add Doctor" button (primary, right)
  - Search input (left)
- **Table**:
  - Columns: Name, Email, Specialization, Status, Actions
  - Status badge: Active (green) / Inactive (gray)
  - Actions: Edit, Deactivate, Remove

**Add/Edit Doctor Modal**:
- **Form Fields**:
  - Name
  - Email
  - Password (if new)
  - Specialization (dropdown)
  - Hospital assignment (pre-filled)
- **Actions**: Save, Cancel

#### Emergency Analytics Section
- **Title**: "Emergency Response Analytics" (H3)
- **Metrics Grid**: 3-column
  - Average Response Time: Large number + trend
  - Total Emergencies: Count + percentage change
  - Success Rate: Percentage + gauge chart

#### Ambulance Response Metrics Table
- **Columns**: Date, Emergency ID, Location, Response Time, Status
- **Sortable**: By date, response time
- **Filterable**: By status, date range
- **Status Badges**: 
  - Pending (yellow)
  - En Route (blue)
  - Arrived (green)
  - Completed (gray)

---

### 2.5 Emergency & Ambulance View

#### Emergency Request Panel (Patient Side)

**Trigger**: SOS Button Click
- **Modal/Full Screen**: Full-screen overlay on mobile, modal on desktop
- **Background**: Emergency red tint `#FFF5F5`

**Request Form** (Minimal, Fast):
- **Auto-filled**:
  - Name (from profile)
  - Phone (from profile)
  - Location (GPS auto-detect with "Use Current Location" button)
- **Manual Override**: 
  - Location input (if GPS fails)
  - Additional notes (optional, collapsed by default)
- **Primary Action**: Large "Request Emergency" button (red, `64px` height)
- **Cancel**: Secondary button, smaller

**Confirmation Screen** (After Request):
- **Status**: "Emergency Requested" (large, bold)
- **Request ID**: Monospace, `18px`
- **Estimated Time**: Large number, `48px`, primary blue
- **Ambulance Details** (when assigned):
  - Ambulance number
  - Driver name
  - Phone number (clickable)
  - Live tracking map (embedded)
- **Status Flow Indicator**:
  - Requested (active)
  - Assigned (pending/active)
  - En Route (pending/active)
  - Arrived (pending/active)
- **Cancel Emergency**: Link at bottom (with confirmation)

#### Hospital/Admin Emergency View

**Active Emergencies Panel** (Real-time)
- **Layout**: List/Grid of active emergency cards
- **Card Structure**:
  - Emergency ID (monospace)
  - Patient name
  - Location (with map pin)
  - Requested time (relative: "2 min ago")
  - Status badge
  - "Assign Ambulance" button (if pending)
  - "View Details" link

**Emergency Detail View**:
- **Patient Info**: Name, Health ID, Phone, Location
- **Status Timeline**: Visual progress bar
  - Request → Assigned → En Route → Arrived
- **Ambulance Assignment**:
  - Available ambulances list
  - Distance from location
  - Estimated arrival time
  - "Assign" button per ambulance
- **Live Tracking**: Map with patient location and ambulance route
- **Actions**: 
  - Update status (dropdown)
  - Contact patient (phone icon)
  - View patient records (link)

**Ambulance Selection Interface**:
- **Map View**: 
  - Patient location (red pin)
  - Available ambulances (blue pins)
  - Distance lines
- **List View** (Alternative):
  - Ambulance ID
  - Current location
  - Distance: `X km`
  - ETA: `X min`
  - Status: Available/Busy
  - "Assign" button

#### Status Flow Design

**Visual Indicator** (Horizontal Progress Bar):
- **States**:
  1. Requested: Red dot, "Requested" label
  2. Assigned: Yellow dot, "Assigned" label, line connecting
  3. En Route: Blue dot, "En Route" label, animated line
  4. Arrived: Green dot, "Arrived" label, completed line

**Color Coding**:
- Requested: Red `#DC3545`
- Assigned: Yellow `#FF9800`
- En Route: Blue `#0066CC`
- Arrived: Green `#00A86B`

**Animation**: 
- Active state: Pulsing dot
- Progress line: Animated fill from left to right
- Status updates: Smooth transition, notification sound (optional)

---

## 3. User Flows

### 3.1 Patient Registration & Health ID Creation

1. **Landing Page** → Click "Access Health ID"
2. **Registration Page**:
   - Form: Name, Email, Phone, Aadhaar (optional), Address
   - Terms & Privacy checkbox
   - "Create Health ID" button
3. **Verification**:
   - OTP sent to phone/email
   - Enter OTP
4. **Health ID Generated**:
   - Display Health ID (monospace, large)
   - QR Code generated
   - "Download QR" button
   - "Link Hospital" CTA
5. **Dashboard** → Redirect to patient dashboard

### 3.2 Patient Viewing Medical Records

1. **Patient Dashboard** → Click "My Health Records"
2. **Records List Page**:
   - Filter: By date, hospital, type
   - Sort: Newest first (default)
   - List/Timeline view toggle
3. **Record Detail**:
   - Click on record card
   - Modal or new page with full details
   - Actions: Download, Share, Print

### 3.3 Doctor Searching & Adding Records

1. **Doctor Dashboard** → Enter Health ID in search
2. **Search Results** → Click patient
3. **Patient Detail** → View existing records (tabs)
4. **Add Record**:
   - Click "Add Record" button
   - Fill form (symptoms, diagnosis, medicines, files)
   - Save
5. **Confirmation** → Record added, appears in timeline

### 3.4 Emergency Request Flow

1. **Any Page** → Click Emergency SOS button
2. **Emergency Modal**:
   - Location auto-detected (or manual entry)
   - Confirm details
   - Click "Request Emergency"
3. **Confirmation**:
   - Request ID shown
   - Status: "Requested"
   - Estimated time displayed
4. **Status Updates** (Real-time):
   - "Assigned" → Ambulance details shown
   - "En Route" → Live tracking map
   - "Arrived" → Confirmation, "Mark Complete" option

### 3.5 Hospital Admin Managing Doctors

1. **Admin Dashboard** → "Doctor Management" section
2. **Doctor List** → View all doctors (table)
3. **Add Doctor**:
   - Click "Add Doctor" button
   - Fill form (name, email, specialization)
   - Save
4. **Edit Doctor**:
   - Click "Edit" on doctor row
   - Update details
   - Save

---

## 4. Responsive Design

### 4.1 Breakpoints

- **Mobile**: `320px - 767px`
- **Tablet**: `768px - 1023px`
- **Desktop**: `1024px - 1439px`
- **Large Desktop**: `1440px+`

### 4.2 Mobile-First Approach

- **Patients**: Mobile-optimized (primary use case)
  - Large touch targets (min `48px`)
  - Simplified navigation (hamburger menu)
  - Stacked layouts
  - Fixed emergency button (always accessible)
  - Bottom navigation (optional, for quick access)

- **Doctors**: Tablet/Desktop optimized
  - Data tables remain functional
  - Side-by-side layouts on larger screens
  - Hover states for efficiency

- **Hospital Admins**: Desktop-first
  - Complex dashboards, charts
  - Multi-column layouts
  - Keyboard shortcuts for power users

### 4.3 Adaptive Components

**Navigation**:
- Desktop: Horizontal menu bar
- Tablet: Collapsible sidebar
- Mobile: Hamburger menu, slide-out drawer

**Tables**:
- Desktop: Full table
- Tablet: Scrollable horizontal table
- Mobile: Card-based layout (each row becomes a card)

**Forms**:
- Desktop: Multi-column where appropriate
- Mobile: Single column, full width inputs

---

## 5. Accessibility (WCAG 2.1 AA Compliance)

### 5.1 Color & Contrast

- **Text Contrast**: Minimum 4.5:1 for body text, 3:1 for large text
- **Interactive Elements**: 3:1 contrast for buttons, links
- **Color Independence**: Never rely solely on color to convey information
  - Use icons, labels, patterns in addition to color
  - Status indicators: Color + text + icon

### 5.2 Keyboard Navigation

- **Tab Order**: Logical, sequential
- **Focus Indicators**: Clear, visible outline (`2px solid #0066CC`)
- **Skip Links**: "Skip to main content" link at top
- **Keyboard Shortcuts**:
  - `Alt + E`: Emergency SOS
  - `Alt + S`: Search
  - `Esc`: Close modals

### 5.3 Screen Readers

- **Semantic HTML**: Proper heading hierarchy (H1 → H2 → H3)
- **ARIA Labels**: 
  - Buttons: Descriptive labels ("Request Emergency", not "Click here")
  - Form inputs: Associated labels
  - Status updates: Live regions for dynamic content
- **Alt Text**: All images, icons have descriptive alt text
- **Landmarks**: `nav`, `main`, `aside`, `footer` properly used

### 5.4 Touch Targets

- **Minimum Size**: `48px × 48px` for all interactive elements
- **Spacing**: `8px` minimum between touch targets
- **Emergency Button**: `64px` minimum (larger for critical actions)

### 5.5 Text & Typography

- **Resizable Text**: Up to 200% without horizontal scrolling
- **Line Height**: Minimum 1.5x for body text
- **Font Size**: Minimum `16px` for body text (prevents zoom on iOS)

### 5.6 Forms

- **Labels**: Always visible, associated with inputs
- **Error Messages**: Clear, specific, positioned near field
- **Required Fields**: Asterisk + "required" text
- **Success Feedback**: Confirmation messages after submission

### 5.7 Motion & Animation

- **Reduced Motion**: Respect `prefers-reduced-motion`
  - Disable animations for users who prefer it
  - Emergency animations: Keep (critical for attention)
- **Animation Duration**: Maximum `5s` for non-essential animations

---

## 6. Loading & Empty States

### 6.1 Loading States

**Skeleton Screens** (Preferred):
- Gray placeholder boxes matching content layout
- Shimmer animation (subtle)
- Used for: Data tables, cards, lists

**Spinners** (For Actions):
- Circular spinner, `32px`, primary blue
- Used for: Button clicks, form submissions
- Text: "Loading..." or "Processing..."

**Progress Indicators**:
- For multi-step processes (registration, file uploads)
- Progress bar with percentage
- Step indicators (1 of 4, 2 of 4, etc.)

### 6.2 Empty States

**No Data**:
- Large icon (`64px`), gray
- Heading: "No [items] yet"
- Description: Explain why it's empty, what user can do
- CTA: Primary button to take action

**No Search Results**:
- Search icon
- "No results found"
- Suggestions: Check spelling, try different keywords
- "Clear filters" link

**Error States**:
- Error icon (red)
- Clear error message
- Suggested actions
- "Try Again" button

---

## 7. Design Rationale

### 7.1 Healthcare Context

**Calm & Trustworthy**:
- Blue/green palette: Associated with healthcare, trust, safety
- Avoid aggressive reds (except emergencies)
- Soft shadows, rounded corners: Approachable, modern
- Clean layouts: Reduce cognitive load, especially in stress scenarios

**Emergency Priority**:
- Red for emergencies: Universal signal for urgency
- Large, always-visible SOS button: Critical for accessibility
- Minimal friction in emergency flow: Every second counts
- Clear status communication: Reduce anxiety

### 7.2 Government Platform Standards

**Professional & Authoritative**:
- Clean, minimal design: No clutter, focus on function
- Consistent branding: Government seal/logo where appropriate
- Clear information hierarchy: Important information prominent
- Accessible to all: WCAG compliance ensures inclusivity

**Data Security Indicators**:
- Lock icons for secure sections
- "Encrypted" badges
- Privacy policy links visible
- Clear data usage explanations

### 7.3 User-Specific Considerations

**Patients (Non-Technical, Mobile-First)**:
- Simple language: Avoid medical jargon
- Large, clear CTAs
- Visual cues: Icons alongside text
- Progressive disclosure: Show essential info first, details on demand
- Mobile-optimized: Touch-friendly, fast loading

**Doctors (Data-Heavy, Efficiency)**:
- Dense information display: More data per screen
- Keyboard shortcuts: Faster workflows
- Search-first: Quick patient lookup
- Structured data: Tables, clear hierarchies
- Less visual decoration: Focus on content

**Hospital Admins (Analytics & Management)**:
- Dashboard overview: Key metrics at a glance
- Drill-down capability: Summary → Detail
- Export options: Download reports, data
- Bulk actions: Manage multiple items efficiently

**Emergency Responders (Speed-Critical)**:
- Minimal UI: Only essential information
- Large touch targets: Easy interaction under stress
- Clear status indicators: Instant understanding
- Audio/visual alerts: Multi-modal feedback

---

## 8. Component Library Summary

### 8.1 Navigation Components
- Header/Navbar
- Sidebar Navigation
- Breadcrumbs
- Pagination
- Tab Navigation

### 8.2 Form Components
- Text Input
- Textarea
- Select/Dropdown
- Checkbox
- Radio Button
- Date Picker
- File Upload
- Search Input

### 8.3 Display Components
- Cards
- Tables
- Lists
- Timeline
- Badges
- Status Indicators
- Progress Bars
- Charts (Line, Bar, Pie)

### 8.4 Feedback Components
- Buttons (Primary, Secondary, Ghost, Emergency)
- Alerts/Notifications
- Modals/Dialogs
- Tooltips
- Loading Spinners
- Empty States

### 8.5 Special Components
- Health ID Card
- QR Code Display
- Emergency SOS Button
- Status Flow Indicator
- Live Tracking Map
- Patient Summary Card

---

## 9. Implementation Notes

### 9.1 Performance Considerations

- **Image Optimization**: WebP format, lazy loading
- **Code Splitting**: Load components on demand
- **Caching**: Static assets, API responses
- **Progressive Web App**: Offline capability for critical features

### 9.2 Browser Support

- **Modern Browsers**: Chrome, Firefox, Safari, Edge (last 2 versions)
- **Mobile**: iOS Safari, Chrome Mobile
- **Graceful Degradation**: Core functionality works without JavaScript

### 9.3 Testing Considerations

- **Accessibility Testing**: Screen readers, keyboard navigation
- **Responsive Testing**: All breakpoints, real devices
- **Performance Testing**: Load times, interaction responsiveness
- **User Testing**: Especially for emergency flows

---

## 10. Future Enhancements

### 10.1 Phase 2 Features
- Dark mode support
- Multi-language support (Hindi, regional languages)
- Voice commands for emergency
- Biometric authentication
- Offline record access

### 10.2 Advanced Features
- AI-powered health insights
- Telemedicine integration
- Medication reminders
- Health goal tracking
- Family health management

---

## Conclusion

This design specification provides a comprehensive foundation for building Swasthya SAMPARK—a modern, accessible, and trustworthy healthcare platform. The design prioritizes user needs, especially in emergency scenarios, while maintaining government-grade reliability and professionalism.

**Key Principles Reinforced**:
- **Trust**: Through clean design, clear communication, security indicators
- **Accessibility**: WCAG AA compliance, inclusive design
- **Efficiency**: Optimized for each user type's workflow
- **Emergency Readiness**: Fast, clear, accessible emergency flows

The design system is scalable, maintainable, and ready for implementation by development teams.

---

**Document Version**: 1.0  
**Last Updated**: 2024  
**Author**: UI/UX Design Team  
**Status**: Ready for Implementation

