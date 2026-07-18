# Ilios Companion App — Mobile Interface Design

## Brand Identity

**Theme:** Santorini rooftop meets Delhi nightlife — editorial, boutique-hotel aesthetic, photo-forward, high-end casual.

### Color Palette

- **Deep Aegean Blue** (#0F4C81): Primary color for headers, navigation, and key UI elements
- **Whitewash White** (#F7F5F0): Main background, creating generous whitespace
- **Warm Gold** (#C9A659): Event/premium accents, loyalty tier badges, highlights
- **Terracotta Sunset** (#E8734A): Primary CTA buttons (Order Now, Reserve, RSVP)
- **Charcoal Ink** (#2B2B2B): Body text, secondary information

### Typography

- **Display/Headings:** Serif font with editorial boutique-hotel feel (Fraunces or Cormorant) — hero moments, screen titles, event names
- **Body/UI:** Clean geometric sans-serif (Manrope or Inter) — menu listings, descriptions, form labels, body text
- **Generous whitespace:** Soft rounded cards (12-16px radius), breathing room between sections

### Visual Language

- Photo-forward layout (hero images for events, menu items, venue ambiance)
- No stock icons, no generic gradients, no default Material Design blue
- Soft, rounded cards with subtle shadows
- Smooth, subtle animations (no bouncy springs)

---

## Screen List

### Authentication & Onboarding

1. **Splash Screen** — Ilios logo, brand colors, 2-second display
2. **Onboarding Screen 1** — "Order directly from Ilios" + hero image of rooftop
3. **Onboarding Screen 2** — "Reserve your table, skip the wait" + reservation image
4. **Onboarding Screen 3** — "Join events, earn rewards" + events/loyalty image
5. **Phone Login Screen** — Phone number input, "Get OTP" button
6. **OTP Verification Screen** — 4-digit OTP input, resend option, timer

### Main App (Tab Navigation)

- **Tab Bar:** Home, Menu, Events, Profile (4 tabs)

#### Tab 1: Home

1. **Home Screen** — Hero banner (current event or promotion), quick action buttons (Reserve, Order, Events), upcoming events carousel, loyalty banner

#### Tab 2: Menu

2. **Menu Browsing Screen** — Category filter (All, Veg, Non-Veg), searchable menu grid/list with item cards (image, name, price, veg tag)
3. **Menu Item Detail Sheet** — Full image, description, price, veg/non-veg tag, quantity selector, "Add to Cart" button
4. **Cart Screen** — Cart items with quantity controls, subtotal, tax, total, "Proceed to Checkout" button
5. **Checkout Screen** — Delivery type selector (Dine-in QR scan / Pickup), address/table info, payment summary, "Pay Now" button (mocked)
6. **Order Confirmation Screen** — Order ID, estimated time, order status tracker (Received → Preparing → Ready)

#### Tab 3: Events

7. **Events Listing Screen** — Upcoming events carousel/list with hero images, date, time, cover charge, "RSVP" button
8. **Event Detail Sheet** — Full event image, DJ/host info, date/time, cover charge, capacity/availability, table reservation option, "RSVP" button
9. **Event RSVP Confirmation Screen** — RSVP confirmation, ticket details, "Add to Calendar" button, push notification opt-in

#### Tab 4: Profile

10. **Profile Screen** — User name, phone, loyalty tier badge (Bronze/Silver/Gold), loyalty points balance, "Redeem" button, "Settings" button
11. **Loyalty Details Screen** — Points breakdown, tier benefits, redemption history, available perks (Free Mocktail, Priority Event Entry, etc.)
12. **Reservation History Screen** — Past and upcoming reservations, status (Confirmed/Seated/No-show/Cancelled), option to rebook
13. **Order History Screen** — Past orders with timestamps, totals, reorder option
14. **Settings Screen** — Push notification toggle, app info, logout button

### Admin Dashboard (Accessible via Admin Login)

15. **Admin Login Screen** — Phone + OTP (same as user login, but with admin flag)
16. **Admin Home Dashboard** — Quick stats (today's revenue, footfall, no-show rate), quick action buttons
17. **Reservations Queue** — Today's reservations list, table assignment, check-in toggle, no-show marking
18. **Live Order Queue** — Kitchen display style, order status update (Received → Preparing → Ready), mark as completed
19. **Events Manager** — Create/edit events, set cover charge, capacity, see RSVP list with checked-in toggle
20. **Menu Manager** — Add/edit/hide items, update prices, upload images
21. **Loyalty Config** — Set points-per-rupee ratio, redemption rules, tier thresholds
22. **Push Notification Composer** — Send to all users or filter by tier, schedule option
23. **Analytics Dashboard** — Daily revenue chart, footfall trends, best-selling items, no-show rate

---

## Primary Content & Functionality

### Home Screen

- **Hero Banner:** Rotating between current event promotion or flash offer
- **Quick Actions:** 3 large buttons (Reserve Table, Order Food, View Events)
- **Loyalty Status:** Current tier badge + points balance
- **Upcoming Events Carousel:** Next 3 events with images, dates, cover charge
- **"Your rooftop evening awaits" CTA** if no reservations

### Menu Browsing

- **Category Tabs:** All, Veg, Non-Veg (sticky at top during scroll)
- **Search Bar:** Real-time search by item name
- **Item Cards:** Image (16:9 aspect), name, price, veg/non-veg icon, availability status
- **Skeleton Loaders:** While menu loads

### Reservation Flow

- **Date/Time Picker:** Calendar + time selector (30-min intervals)
- **Party Size:** Stepper (1-8 guests)
- **Table Preference:** Optional (window seat, corner, etc.)
- **Live Availability:** Show available time slots in green, unavailable in gray
- **Deposit Amount:** Display refundable deposit (e.g., ₹500 per person)
- **Payment (Mocked):** Toast confirmation "Reservation locked!"

### Events & RSVP

- **Event Cards:** Hero image, title, date/time, DJ/host, cover charge
- **RSVP Options:**
  - Pay cover charge only (standing)
  - Reserve table for event (seated, includes cover charge)
- **Calendar Integration:** "Add to Calendar" button (Google Calendar API)
- **Push Reminder:** 2 hours before event

### Loyalty & Rewards

- **Tier Display:** Bronze/Silver/Gold badge with next tier threshold
- **Points Breakdown:** Points from orders, reservations, events
- **Redemption Options:** Free Mocktail (50 pts), Priority Event Entry (100 pts), ₹500 credit (250 pts)
- **Redemption History:** List of redeemed perks with dates

### Admin Dashboard

- **Reservations Queue:** Table number, party size, time, guest name, check-in toggle
- **Order Queue (Kitchen Display):** Order ID, items, special instructions, status update buttons
- **Event RSVP List:** Event name, RSVP count, checked-in count, list of guests
- **Menu Editor:** Quick add/edit/hide items with inline price updates
- **Analytics:** Revenue chart (daily), footfall by hour, best sellers, no-show %

---

## Key User Flows

### Flow 1: Reserve a Table

1. User taps "Reserve" button on Home
2. Selects date → time → party size
3. Sees available slots (live availability)
4. Enters table preference (optional)
5. Reviews deposit amount (₹500/person)
6. Taps "Confirm & Pay"
7. Payment screen (mocked) → Toast "Reservation locked!"
8. Confirmation screen with reservation ID, WhatsApp confirmation (mocked)
9. Reservation appears in Profile → Reservation History

### Flow 2: Order Food

1. User taps "Order" button on Home or Menu tab
2. Browses menu by category or search
3. Taps item → detail sheet opens
4. Adjusts quantity → "Add to Cart"
5. Continues shopping or taps Cart icon
6. Reviews cart, adjusts quantities
7. Selects delivery type (Dine-in QR / Pickup)
8. If Dine-in: scans QR code on arrival (optional for v1, can be manual table entry)
9. Reviews order total
10. Taps "Pay Now" (mocked payment)
11. Toast "Order received!" + order ID
12. Order status screen (Received → Preparing → Ready)
13. Push notification when ready

### Flow 3: RSVP to Event

1. User taps Events tab
2. Browses upcoming events carousel
3. Taps event → detail sheet opens
4. Reviews event details (DJ, cover charge, capacity)
5. Chooses RSVP option (Standing / Reserved Table)
6. If Reserved Table: selects date/time for table
7. Taps "RSVP & Pay"
8. Payment screen (mocked) → Toast "RSVP confirmed!"
9. Confirmation screen with ticket details
10. "Add to Calendar" button → opens Google Calendar
11. Push reminder 2 hours before event

### Flow 4: Earn & Redeem Loyalty Points

1. User completes order or reservation
2. Backend auto-credits points (e.g., ₹100 spent = 10 points)
3. User sees "You earned 10 points!" toast
4. Profile screen shows updated points balance
5. User taps "Redeem" on Profile
6. Browses available perks (Free Mocktail, Priority Event Entry, etc.)
7. Taps perk → confirmation dialog
8. Points deducted, perk added to account
9. Toast "Perk redeemed! Use code at venue"

### Flow 5: Admin — Update Order Status

1. Admin logs in (phone + OTP with admin flag)
2. Taps Admin Dashboard
3. Views Live Order Queue (kitchen display)
4. Taps order → status update buttons (Preparing, Ready, Completed)
5. Taps "Preparing" → order moves to "Preparing" section
6. Customer receives push notification "Your order is being prepared"
7. Admin taps "Ready" → customer receives "Your order is ready!"

---

## Empty States & Loading States

### Empty States

- **No Reservations Yet:** "Your rooftop evening awaits, tap to reserve" + hero image
- **No Orders Yet:** "Hungry? Browse our menu" + menu button
- **No Events Currently:** "Next event drops soon, turn on notifications" + notification toggle
- **No Loyalty Points Yet:** "Earn points with every order and reservation" + order button

### Loading States

- **Menu Loading:** Skeleton cards (image placeholder, text lines)
- **Events Loading:** Skeleton event cards
- **Order Status:** Animated progress bar (Received → Preparing → Ready)
- **Payment Processing:** Spinner with "Processing payment..." text (mocked, instant)

---

## Error Handling

### Payment Failure

- Toast: "Payment failed. Tap to retry"
- Retry button → re-attempt payment (mocked, always succeeds)

### Table Unavailable

- Toast: "No tables available at this time"
- Suggest nearest available slot with "Book this instead?" button

### Network Error

- Banner at top: "No internet connection" with retry button
- Graceful degradation: show cached data if available

### Push Permission Denied

- Onboarding: "Turn on notifications to get updates about your order and events"
- If denied: show in-app toast instead of push

---

## Design Tokens (Tailwind Config)

```
Colors:
- primary: #0F4C81 (Deep Aegean Blue)
- background: #F7F5F0 (Whitewash White)
- accent: #C9A659 (Warm Gold)
- cta: #E8734A (Terracotta Sunset)
- text: #2B2B2B (Charcoal Ink)
- surface: #FFFFFF (Card backgrounds)
- border: #E5E7EB (Light gray for dividers)
- success: #22C55E (Green for confirmations)
- warning: #F59E0B (Orange for alerts)
- error: #EF4444 (Red for errors)

Typography:
- Display: Fraunces (serif) — 32px, 28px headings
- Body: Manrope/Inter (sans) — 16px body, 14px secondary, 12px captions
- Line Height: 1.5 for body, 1.2 for headings

Spacing:
- xs: 4px
- sm: 8px
- md: 16px
- lg: 24px
- xl: 32px

Border Radius:
- sm: 8px
- md: 12px
- lg: 16px
- full: 9999px (pills, badges)

Shadows:
- sm: 0 1px 2px rgba(0,0,0,0.05)
- md: 0 4px 6px rgba(0,0,0,0.1)
- lg: 0 10px 15px rgba(0,0,0,0.1)
```

---

## Interaction Patterns

### Press Feedback

- **Primary Buttons (CTA):** Scale 0.97 + light haptic feedback
- **List Items / Cards:** Opacity 0.7 on press
- **Icons / Minor Actions:** Opacity 0.6 on press

### Animations

- **Page Transitions:** Subtle fade-in (250ms)
- **Button Press:** Scale feedback (80ms)
- **Loading Spinners:** Smooth rotation
- **Toast Notifications:** Slide up, auto-dismiss after 3s

### Navigation

- **Tab Bar:** Always visible, 4 tabs (Home, Menu, Events, Profile)
- **Modal Sheets:** Swipe down to dismiss, rounded top corners
- **Back Navigation:** Swipe left or back button in header

---

## Accessibility

- **Color Contrast:** All text meets WCAG AA standards (4.5:1 for body)
- **Touch Targets:** Minimum 44px × 44px for all interactive elements
- **Text Sizing:** Respects system font size settings
- **Haptic Feedback:** Optional, can be disabled in settings
- **Screen Reader:** All images have alt text, buttons have labels

---

## Notes

- **Single Venue:** No multi-location support in v1
- **No Delivery:** Pickup and dine-in only
- **No Social Feed:** Focus on core ordering, reservations, events
- **Mocked Payments:** Razorpay, OTP, WhatsApp confirmations are mocked for v1
- **Admin Access:** Same app, admin login via phone + OTP with admin flag
- **Push Notifications:** In-app toasts for v1, real push when device build available
