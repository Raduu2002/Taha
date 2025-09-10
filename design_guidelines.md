# Design Guidelines: Fast Food Restaurant Employee App

## Design Approach
**System-Based Approach**: Material Design adapted for touch-optimized productivity
- Prioritizing functionality and efficiency over visual flair
- Large touch targets and clear visual hierarchy for fast-paced restaurant environment
- Clean, utilitarian aesthetic that reduces cognitive load during busy periods

## Core Design Elements

### A. Color Palette
**Status-Based Color System (Dark Mode Optimized):**
- Nuevo (New): 0 85% 55% - Bright red for urgency
- En preparación: 45 90% 50% - Warm orange-yellow for active work
- Listo: 120 60% 45% - Muted green for completion
- Entregado: 210 15% 40% - Cool gray for archived state

**Interface Colors:**
- Background: 220 15% 8% - Deep charcoal
- Card backgrounds: 220 10% 12% - Slightly lighter panels
- Text primary: 0 0% 95% - High contrast white
- Text secondary: 0 0% 70% - Muted for less important info

### B. Typography
**Primary Font**: Inter via Google Fonts
- Headers: 24px, semi-bold (order IDs, customer names)
- Body text: 16px, regular (order details, addresses)
- Status labels: 14px, medium weight
- Timestamps: 12px, regular

### C. Layout System
**Tailwind Spacing Units**: 4, 6, 8, 12, 16
- Card padding: p-6
- Section spacing: space-y-8
- Button heights: h-12 (optimized for touch)
- Icon sizes: w-6 h-6

### D. Component Library

**Order Cards:**
- Large touch-friendly cards (min-height: 200px)
- Prominent status indicator bar on left edge
- Customer info hierarchy: Name (largest) → Phone → Address
- Order details in readable chunks with proper spacing
- Action buttons spanning full width at bottom

**Navigation Tabs:**
- Fixed header with horizontal scroll for status filters
- Active tab highlighted with corresponding status color
- Touch targets minimum 44px height

**Status Change Interface:**
- Large, clearly labeled buttons for each status transition
- Color-coded to match destination status
- Confirmation feedback through subtle background flash

**Search Component:**
- Prominent search bar at top of interface
- Large input field with clear placeholder text
- Real-time filtering without additional UI complexity

### E. Mobile Optimization
- Single-column layout for cards
- Generous whitespace between interactive elements
- Pull-to-refresh gesture support
- Auto-refresh indicator in header
- Sticky navigation tabs for constant access to filters

## Key Interaction Patterns
- **Touch-First Design**: All interactive elements minimum 44px
- **Visual Feedback**: Immediate color changes on status updates
- **Auto-Refresh**: Subtle indicator every 30 seconds for new orders
- **Quick Actions**: One-tap status changes with visual confirmation
- **Error States**: Clear messaging for connectivity issues

## Images
No images required - this is a purely functional interface focused on text-based order information and status management.